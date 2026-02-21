# 03 — Analysis Pipeline

> Eye detection and speech-to-text. Runs on the **render server** as a KeyDB stream consumer. Results stored in KeyDB ([spec 09](./09-inter-service-protocol.md)).

## Overview

```
stream:analysis message
    │
    ├── Download media from S3 to temp
    │
    ├──► NVDEC decode ──► SCRFD (ONNX/CUDA) ──► KeyDB media:{id}:eyes
    │
    └──► FFmpeg audio extract ──► whisper-rs (CUDA) ──► KeyDB media:{id}:speech
    │
    ├── Publish completion event
    ├── XACK stream message
    └── Cleanup temp file
```

Eye detection and speech recognition run concurrently as independent `tokio::spawn_blocking` tasks.

## Stream Consumer Loop

The render server consumes analysis jobs from `stream:analysis` via XREADGROUP:

```rust
pub async fn analysis_consumer_loop(
    state: Arc<RenderServerState>,
    shutdown: CancellationToken,
) {
    // On startup, reclaim pending messages from crashed workers
    let reclaimed = state.keydb.autoclaim_jobs(
        "stream:analysis", "analysis-workers", &state.consumer_id, 300_000
    ).await;
    for (msg_id, job) in reclaimed {
        process_analysis_job(&state, &msg_id, job).await;
    }

    // Main consumer loop
    loop {
        if shutdown.is_cancelled() {
            tracing::info!("Analysis consumer shutting down");
            break;
        }

        match state.keydb.read_job(
            "stream:analysis", "analysis-workers", &state.consumer_id
        ).await {
            Ok(Some((msg_id, job))) => {
                process_analysis_job(&state, &msg_id, job).await;
            }
            Ok(None) => continue, // timeout, loop again
            Err(e) => {
                tracing::error!("Error reading from stream:analysis: {e}");
                tokio::time::sleep(std::time::Duration::from_secs(1)).await;
            }
        }
    }
}

async fn process_analysis_job(
    state: &RenderServerState,
    msg_id: &str,
    job: JobMessage,
) {
    let JobMessage::Analysis { task_id, project_id, media_id, types } = job else {
        tracing::error!("Received non-analysis job on stream:analysis");
        return;
    };

    // 1. Update task to running
    if let Err(e) = update_task_status(&state.keydb, task_id, TaskStatus::Running).await {
        tracing::error!("Failed to update task status: {e}");
        return;
    }

    // 2. Download media from S3
    let media_info = match state.keydb.get_media_info(media_id).await {
        Ok(Some(info)) => info,
        Ok(None) => {
            finalize_task(&state.keydb, task_id, TaskStatus::Failed, None,
                Some(TaskError { code: "MEDIA_NOT_FOUND".into(), message: format!("Media {media_id} not found") })).await;
            state.keydb.ack_job("stream:analysis", "analysis-workers", msg_id).await;
            return;
        }
        Err(e) => {
            tracing::error!("Failed to get media info: {e}");
            return;
        }
    };

    let media_path = match state.media_cache.get_or_download(&state.s3, &media_info.s3_key, media_id).await {
        Ok(path) => path,
        Err(e) => {
            finalize_task(&state.keydb, task_id, TaskStatus::Failed, None,
                Some(TaskError { code: "S3_UNAVAILABLE".into(), message: e.to_string() })).await;
            state.keydb.ack_job("stream:analysis", "analysis-workers", msg_id).await;
            return;
        }
    };

    // 3. Run analysis
    let result = run_analysis(state, project_id, media_id, &media_path, &types, task_id).await;

    // 4. Finalize
    match result {
        Ok(_) => {
            finalize_task(&state.keydb, task_id, TaskStatus::Completed, None, None).await;
            state.keydb.publish_event(
                &format!("events:project:{project_id}"),
                &ProjectEvent::AnalysisCompleted { project_id, media_id, task_id, timestamp: now_rfc3339() },
            ).await;
        }
        Err(e) => {
            finalize_task(&state.keydb, task_id, TaskStatus::Failed, None,
                Some(TaskError { code: error_to_code(&e), message: e.to_string() })).await;
            state.keydb.publish_event(
                &format!("events:project:{project_id}"),
                &ProjectEvent::AnalysisFailed { project_id, media_id, task_id, error: e.to_string(), timestamp: now_rfc3339() },
            ).await;
        }
    }

    // 5. XACK
    state.keydb.ack_job("stream:analysis", "analysis-workers", msg_id).await;
}
```

---

## S3 Media Download

Before analysis, the media file is downloaded from S3 to the render server's local temp directory (or served from the LRU media cache):

```rust
let media_path = state.media_cache.get_or_download(
    &state.s3, &media_info.s3_key, media_id
).await?;
```

See [spec 05](./05-render-pipeline.md#media-cache) for `MediaCache` details.

---

## Eye Detection

### Model

- **Model**: SCRFD-2.5G with keypoints (BNKPS variant)
- **File**: `models/scrfd_2.5g_bnkps.onnx`
- **Framework**: ONNX Runtime via `ort` crate, CUDA Execution Provider
- **Input**: RGB image, resized to 640x640
- **Output**: bounding boxes + 5 keypoints (left eye, right eye, nose, mouth left, mouth right)

### Eye Center Calculation

From SCRFD's 5 keypoints, extract the eye center:

```rust
pub struct EyePoint {
    pub x: f32,  // in source frame coordinates
    pub y: f32,
    pub confidence: f32,
}

pub fn eye_center(left_eye: (f32, f32), right_eye: (f32, f32), det_confidence: f32) -> EyePoint {
    EyePoint {
        x: (left_eye.0 + right_eye.0) / 2.0,
        y: (left_eye.1 + right_eye.1) / 2.0,
        confidence: det_confidence,
    }
}
```

### Multi-Face Handling

When multiple faces are detected in a frame:

1. Compute area of each bounding box
2. Select the face with the **largest area** (assumed primary speaker)
3. Store only that face's eye center

### Frame Processing Pipeline

```rust
pub struct EyeDetector {
    session: ort::Session,  // ONNX Runtime session with CUDA EP
}

impl EyeDetector {
    pub fn new(model_path: &Path) -> Result<Self, AnalysisError> {
        let session = ort::Session::builder()?
            .with_execution_providers([ort::CUDAExecutionProvider::default().build()])?
            .commit_from_file(model_path)?;
        Ok(Self { session })
    }

    /// Process a single frame. Returns None if no face detected.
    pub fn detect(&self, frame_rgb: &[u8], width: u32, height: u32) -> Result<Option<EyePoint>, AnalysisError> {
        // 1. Resize to 640x640 (letterbox)
        // 2. Normalize to [0, 1] float32
        // 3. Run ONNX inference
        // 4. Post-process: NMS, select largest face
        // 5. Extract eye keypoints, compute center
        // 6. Scale coordinates back to original resolution
        todo!()
    }
}
```

### Frame Decoding

Use rsmpeg with NVDEC hardware decoder:

```rust
// Decode pipeline:
// 1. Open input with rsmpeg AVFormatContext
// 2. Find video stream
// 3. Create decoder with hw_device_ctx (CUDA)
// 4. For each packet: send_packet -> receive_frame
// 5. Transfer frame from GPU to CPU (av_hwframe_transfer_data) for ONNX input
// 6. Convert to RGB if needed (NV12 -> RGB via swscale or GPU)
```

**Optimization**: Process every frame (not keyframes only). Eye tracking needs per-frame resolution for smooth zoom.

### Output

Store results in KeyDB at `media:{media_id}:eyes`. Schema defined in [spec 09](./09-inter-service-protocol.md#mediamedia_ideyes).

### Large Eye Data

If the serialized eye tracking JSON exceeds 512 KB, upload the data to S3 and store a redirect reference in KeyDB:

```rust
let eye_json = serde_json::to_string(&eye_data)?;
if eye_json.len() > 512 * 1024 {
    // Upload to S3
    let s3_key = format!("projects/{project_id}/analysis/{media_id}.eyes.json");
    state.s3.upload_bytes(eye_json.as_bytes(), &s3_key, "application/json").await?;

    // Store redirect in KeyDB
    let redirect = EyeTrackingRedirect {
        media_id,
        source_width: eye_data.source_width,
        source_height: eye_data.source_height,
        fps: eye_data.fps,
        frames_s3_key: s3_key,
    };
    state.keydb.set_eye_data(media_id, &redirect).await?;
} else {
    state.keydb.set_eye_data(media_id, &eye_data).await?;
}
```

### Progress Reporting

Progress = `frames_processed / total_frames`. Updated every 30 frames (roughly every second at 30fps). Written to KeyDB and published via pub/sub:

```rust
report_progress(&state.keydb, task_id, frames_processed, total_frames, "eye_detection").await?;
```

---

## Speech-to-Text

### Model

- **Model**: Whisper Large-V3 (GGML quantized)
- **File**: `models/ggml-large-v3.bin`
- **Framework**: whisper-rs (binds whisper.cpp), CUDA acceleration
- **Language**: Russian only (hardcoded `"ru"`)

### Configuration

```rust
pub fn create_whisper_context(model_path: &Path) -> Result<WhisperContext, AnalysisError> {
    let ctx = WhisperContext::new_with_params(
        model_path.to_str().unwrap(),
        WhisperContextParameters::default(),  // uses CUDA if available
    )?;
    Ok(ctx)
}

pub fn transcribe(ctx: &WhisperContext, audio_pcm: &[f32]) -> Result<SpeechData, AnalysisError> {
    let mut params = FullParams::new(SamplingStrategy::Greedy { best_of: 1 });
    params.set_language(Some("ru"));
    params.set_token_timestamps(true);  // word-level timestamps
    params.set_no_speech_threshold(0.6);
    params.set_print_progress(false);
    params.set_print_realtime(false);
    params.set_print_timestamps(false);

    let mut state = ctx.create_state()?;
    state.full(params, &audio_pcm)?;

    // Extract segments and word-level timestamps
    let mut segments = Vec::new();
    for i in 0..state.full_n_segments()? {
        let start_ms = (state.full_get_segment_t0(i)? * 10) as u64;
        let end_ms = (state.full_get_segment_t1(i)? * 10) as u64;
        let text = state.full_get_segment_text(i)?;

        let mut words = Vec::new();
        for j in 0..state.full_n_tokens(i)? {
            let token_data = state.full_get_token_data(i, j)?;
            let token_text = state.full_get_token_text(i, j)?;
            let trimmed = token_text.trim();
            if trimmed.is_empty() || trimmed.starts_with('[') {
                continue;  // skip special tokens
            }
            words.push(WordTiming {
                word: trimmed.to_string(),
                start_ms: (token_data.t0 * 10) as u64,
                end_ms: (token_data.t1 * 10) as u64,
            });
        }

        segments.push(SpeechSegment { start_ms, end_ms, text, words });
    }

    Ok(SpeechData {
        media_id: Ulid::default(), // set by caller
        language: "ru".to_string(),
        segments,
    })
}
```

### Audio Extraction

```rust
// 1. Open media file with rsmpeg (from local temp path)
// 2. Find audio stream
// 3. Decode all audio packets
// 4. Resample to 16kHz mono f32 (whisper.cpp requirement)
// 5. Pass PCM buffer to whisper
```

Use rsmpeg's `SwrContext` for resampling.

### Output

Store results in KeyDB at `media:{media_id}:speech`. Schema defined in [spec 09](./09-inter-service-protocol.md#mediamedia_idspeech).

### Progress Reporting

Whisper processes in segments. Progress = `audio_processed_seconds / total_audio_seconds`. Updated per segment completion, written to KeyDB.

---

## Auto-Trim Calculation

Computed on-demand by the API server (not by the render server), from speech data read from KeyDB:

```rust
pub struct AutoTrim {
    pub media_id: Ulid,
    pub suggested_trim_start_ms: u64,
    pub suggested_trim_end_ms: u64,
    pub speech_start_ms: u64,
    pub speech_end_ms: u64,
    pub padding_ms: u64,
}

pub fn calculate_auto_trim(speech: &SpeechData, duration_ms: u64) -> AutoTrim {
    let padding_ms: u64 = 400;

    let speech_start = speech.segments.first().map(|s| s.start_ms).unwrap_or(0);
    let speech_end = speech.segments.last().map(|s| s.end_ms).unwrap_or(duration_ms);

    AutoTrim {
        media_id: speech.media_id,
        suggested_trim_start_ms: speech_start.saturating_sub(padding_ms),
        suggested_trim_end_ms: (speech_end + padding_ms).min(duration_ms),
        speech_start_ms: speech_start,
        speech_end_ms: speech_end,
        padding_ms,
    }
}
```

---

## Model Management

### Loading

Models are loaded once at render-server startup and shared across jobs:

```rust
pub struct AnalysisModels {
    pub eye_detector: EyeDetector,        // ONNX session (thread-safe)
    pub whisper_ctx: Arc<WhisperContext>,  // whisper context (thread-safe)
}
```

Stored in `RenderServerState` and passed to analysis tasks.

### Missing Models

If a model file is missing at startup:
- Log a warning (not an error — analysis is optional)
- Analysis jobs requiring the missing model fail with `MODEL_NOT_AVAILABLE` error, written to the task in KeyDB

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Media has no audio track | Skip speech analysis, write `speech.status = "not_applicable"` to KeyDB |
| Corrupt/undecodable frame | Skip frame, set `eyes: null` for that frame, log warning |
| CUDA OOM during eye detection | Fail the task with `CUDA_OUT_OF_MEMORY` error in KeyDB |
| CUDA OOM during whisper | Fail the task with `CUDA_OUT_OF_MEMORY` error in KeyDB |
| Model file missing | Fail the task with `MODEL_NOT_AVAILABLE` error in KeyDB |
| Unsupported codec | Fail with `UNSUPPORTED_CODEC` error in KeyDB |
| S3 download failure | Fail with `S3_UNAVAILABLE` error in KeyDB |

All errors propagate to the task status in KeyDB, visible via `GET /api/v1/tasks/:task_id` on the API server.

---

## Concurrency Constraints

- Eye detection and speech for the **same** media file run concurrently (they use different GPU resources: ONNX session vs whisper.cpp)
- **One job at a time per worker instance** — the consumer loop processes one job, then reads the next
- Multiple render server instances distribute work via consumer groups
- Analysis tasks run on `tokio::spawn_blocking` (they are CPU/GPU-bound)
- Cancellation is checked between media files (for multi-media analysis) by reading task status from KeyDB

---

## Cross-References

- Output schemas (KeyDB) → [spec 09](./09-inter-service-protocol.md)
- API endpoints → [spec 02](./02-rest-api.md#analysis)
- Eye data consumed by zoom → [spec 04](./04-timeline-model.md#zoom-target-resolution)
- Error types → [spec 08](./08-error-handling-and-concurrency.md)
- Media cache → [spec 05](./05-render-pipeline.md#media-cache)
