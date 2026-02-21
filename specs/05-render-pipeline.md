# 05 — Render Pipeline

> Composites timeline entries into final video. Runs on the **render server** as a KeyDB stream consumer. Consumes timeline ([spec 04](./04-timeline-model.md)) and analysis data ([spec 03](./03-analysis-pipeline.md)). Uses GPU shaders ([spec 06](./06-gpu-shaders.md)) and subtitle rendering ([spec 07](./07-subtitle-rendering.md)).

## Stream Consumer Loop

The render server consumes jobs from `stream:render` via XREADGROUP:

```rust
pub async fn render_consumer_loop(
    state: Arc<RenderServerState>,
    shutdown: CancellationToken,
) {
    // On startup, reclaim pending messages from crashed workers
    let reclaimed = state.keydb.autoclaim_jobs(
        "stream:render", "render-workers", &state.consumer_id, 300_000
    ).await;
    for (msg_id, job) in reclaimed {
        process_render_job(&state, &msg_id, job).await;
    }

    // Main consumer loop
    loop {
        if shutdown.is_cancelled() {
            tracing::info!("Render consumer shutting down");
            break;
        }

        match state.keydb.read_job(
            "stream:render", "render-workers", &state.consumer_id
        ).await {
            Ok(Some((msg_id, job))) => {
                process_render_job(&state, &msg_id, job).await;
            }
            Ok(None) => continue, // timeout, loop again
            Err(e) => {
                tracing::error!("Error reading from stream:render: {e}");
                tokio::time::sleep(std::time::Duration::from_secs(1)).await;
            }
        }
    }
}
```

### Job Processing Flow

```
Receive stream message
    │
    ├── Update task status to "running" in KeyDB
    │
    ├── Read project meta, timeline, analysis from KeyDB
    │
    ├── Download media files from S3 (or use cache)
    │
    ├── Run GPU render pipeline (unchanged from monolith)
    │   ├── For each frame: decode → color convert → zoom → transition → subtitle → encode
    │   ├── Update progress in KeyDB + publish to events:task:{task_id}
    │   └── Check cancellation every ~30 frames
    │
    ├── Upload rendered file to S3
    │
    ├── Update render info + task status in KeyDB
    │
    ├── Publish completion event to events:project:{project_id}
    │
    ├── XACK the stream message
    │
    └── Cleanup temp files
```

---

## Pipeline Overview

```
For each output frame:
  ┌─────────────────────────────────────────────┐
  │ 1. Decode source frame (NVDEC)              │
  │ 2. Upload to GPU (if not already there)     │
  │ 3. Color convert NV12 → RGBA (GPU shader)   │
  │ 4. Apply zoom + crop (GPU shader)           │
  │ 5. Apply transition (GPU shader, if active)  │
  │ 6. Composite subtitles (GPU shader)         │
  │ 7. Color convert RGBA → NV12 (GPU shader)   │
  │ 8. Encode (NVENC)                           │
  └─────────────────────────────────────────────┘
```

Frames stay on GPU memory from step 2 through step 7. Only the encoded bitstream leaves the GPU.

## Render Modes

### Preview

- **Codec**: H.264 (NVENC)
- **Bitrate**: 5 Mbps
- **Preset**: `p1` (fastest)
- **Resolution**: output resolution (no downscale — zoom quality matters)
- **Purpose**: quick iteration, AI agent inspection

### Final

- **Codec**: H.264 (NVENC)
- **Bitrate**: 20 Mbps
- **Preset**: `p5` (balanced)
- **Resolution**: output resolution
- **Audio**: AAC 192kbps
- **Purpose**: production output

## Render Stages

### Stage 1: Frame Decode (NVDEC)

```rust
pub struct FrameDecoder {
    format_ctx: AVFormatContext,
    decoder: AVCodecContext,  // with hw_device_ctx = CUDA
    video_stream_index: usize,
}

impl FrameDecoder {
    /// Seek to a specific timestamp and decode the frame.
    pub fn decode_frame_at(&mut self, timestamp_ms: u64) -> Result<GpuFrame, RenderError> {
        // 1. av_seek_frame to nearest keyframe before timestamp
        // 2. Decode forward to exact frame
        // 3. Frame is in GPU memory (CUDA surface, NV12 format)
        todo!()
    }
}
```

The decoded frame is an NV12 surface in CUDA memory.

### Stage 2: Color Conversion (NV12 → RGBA)

GPU compute shader converts NV12 to RGBA for processing. See [spec 06](./06-gpu-shaders.md#color-conversion-shader).

**Vulkan-CUDA interop**: The CUDA NV12 surface is imported into wgpu via Vulkan external memory. See [spec 06](./06-gpu-shaders.md#vulkan-cuda-interop).

### Stage 3: Zoom + Crop

For each frame:

1. Determine current time within the entry
2. Find bracketing zoom keyframes
3. Resolve `ZoomTarget::Eyes` from analysis data (read from KeyDB)
4. Interpolate zoom factor and center point with easing
5. Compute source crop rectangle from zoom factor + center
6. Run zoom shader: sample source at crop region, output to target resolution

```rust
pub struct ZoomParams {
    pub center_x: f32,  // 0.0–1.0 in source
    pub center_y: f32,
    pub zoom_factor: f32,
    pub source_width: u32,
    pub source_height: u32,
    pub output_width: u32,
    pub output_height: u32,
}

impl ZoomParams {
    /// Compute the source crop rectangle.
    pub fn crop_rect(&self) -> CropRect {
        let crop_w = self.source_width as f32 / self.zoom_factor;
        let crop_h = self.source_height as f32 / self.zoom_factor;

        // Clamp center so crop doesn't go out of bounds
        let cx = self.center_x * self.source_width as f32;
        let cy = self.center_y * self.source_height as f32;

        let left = (cx - crop_w / 2.0).clamp(0.0, self.source_width as f32 - crop_w);
        let top = (cy - crop_h / 2.0).clamp(0.0, self.source_height as f32 - crop_h);

        CropRect { left, top, width: crop_w, height: crop_h }
    }
}
```

Shader details in [spec 06](./06-gpu-shaders.md#zoom-shader).

### Stage 4: Transition Compositing

When the current output time falls within a transition region:

1. Decode and process frames from **both** adjacent entries
2. Compute transition progress `t` (0.0 → 1.0)
3. Run transition shader to blend/composite the two frames

```rust
pub fn is_in_transition(
    timeline: &Timeline,
    entry_index: usize,
    time_in_entry_ms: u64,
) -> Option<TransitionState> {
    let entry = &timeline.entries[entry_index];
    let duration = entry.duration_ms();

    // Check transition_out at end of current entry
    if let Some(ref tr) = entry.transition_out {
        let tr_start = duration.saturating_sub(tr.duration_ms as u64);
        if time_in_entry_ms >= tr_start {
            let t = (time_in_entry_ms - tr_start) as f32 / tr.duration_ms as f32;
            return Some(TransitionState {
                transition_type: tr.transition_type,
                progress: t,
                next_entry_index: entry_index + 1,
                time_in_next_ms: time_in_entry_ms - tr_start,
            });
        }
    }

    None
}
```

Shader details in [spec 06](./06-gpu-shaders.md#transition-shaders).

### Stage 5: Subtitle Burn-In

1. Determine which speech words are active at the current frame time
2. Shape and rasterize text via cosmic-text + swash → RGBA texture (see [spec 07](./07-subtitle-rendering.md))
3. Upload subtitle texture to GPU
4. Composite over the frame with alpha blending shader

The subtitle texture is cached and only re-rasterized when the visible text changes.

### Stage 6: Color Conversion (RGBA → NV12)

Shader converts back to NV12 for NVENC input. See [spec 06](./06-gpu-shaders.md#color-conversion-shader).

### Stage 7: Encode (NVENC)

```rust
pub struct FrameEncoder {
    encoder: AVCodecContext,  // NVENC H.264
    format_ctx: AVFormatContext,
    video_stream_index: usize,
    audio_stream_index: Option<usize>,
}

impl FrameEncoder {
    pub fn new(path: &Path, settings: &EncoderSettings) -> Result<Self, RenderError> {
        // 1. Open output format context (.mp4)
        // 2. Create video stream with NVENC codec
        // 3. Set bitrate, preset, profile
        // 4. If audio: create audio stream (AAC)
        // 5. Write header
        todo!()
    }

    pub fn encode_frame(&mut self, gpu_frame: &GpuFrame) -> Result<(), RenderError> {
        // 1. Transfer NV12 surface to NVENC input
        // 2. Send frame
        // 3. Receive and write packets
        todo!()
    }
}
```

---

## S3 Media Download

Before rendering, media files must be downloaded from S3 to a local temp directory:

```rust
pub async fn download_media_for_render(
    s3: &S3Client,
    media_cache: &MediaCache,
    media_infos: &[MediaInfo],
) -> Result<HashMap<Ulid, PathBuf>, RenderError> {
    let mut paths = HashMap::new();

    for info in media_infos {
        let local_path = media_cache.get_or_download(s3, &info.s3_key, info.id).await?;
        paths.insert(info.id, local_path);
    }

    Ok(paths)
}
```

---

## Media Cache

LRU cache for S3 media downloads on the render server's local filesystem. Avoids re-downloading the same media file for multiple operations (analysis + render, or re-renders).

```rust
pub struct MediaCache {
    cache_dir: PathBuf,
    max_size_bytes: u64,
    /// Maps s3_key → local path
    entries: Mutex<LruCache<String, PathBuf>>,
}

impl MediaCache {
    pub async fn get_or_download(
        &self,
        s3: &S3Client,
        s3_key: &str,
        media_id: Ulid,
    ) -> Result<PathBuf, RenderError> {
        // 1. Check if file exists in cache
        // 2. If yes, update LRU position and return path
        // 3. If no, download from S3 to cache_dir
        // 4. Evict oldest entries if cache exceeds max_size_bytes
        // 5. Return local path
        todo!()
    }

    pub fn invalidate(&self, s3_key: &str) {
        // Remove entry and delete local file
    }
}
```

Cache directory: `{TEMP_DIR}/media-cache/`. Max size configured via `MEDIA_CACHE_SIZE_MB` env var (default 2048 MB).

---

## S3 Upload

After rendering, the output file is uploaded to S3:

```rust
pub async fn upload_render_to_s3(
    s3: &S3Client,
    local_path: &Path,
    project_id: Ulid,
    render_id: Ulid,
) -> Result<String, RenderError> {
    let s3_key = format!("projects/{project_id}/renders/{render_id}.mp4");
    s3.upload_file(local_path, &s3_key).await?;
    Ok(s3_key)
}
```

---

## Progress Reporting

Progress is written to KeyDB and published via pub/sub:

```rust
pub async fn report_progress(
    keydb: &mut KeyDbClient,
    task_id: Ulid,
    frames_rendered: u64,
    total_frames: u64,
    stage: &str,
) -> Result<(), RenderError> {
    let progress = frames_rendered as f64 / total_frames as f64;

    // Update task in KeyDB
    let mut task = keydb.get_task(task_id).await?
        .ok_or(AppError::TaskNotFound(task_id))?;
    task.progress = Some(progress);
    task.updated_at = now_rfc3339();
    keydb.set_task(&task).await?;

    // Publish to pub/sub
    let update = TaskProgressUpdate {
        task_id,
        progress,
        stage: stage.to_string(),
        updated_at: task.updated_at.clone(),
    };
    keydb.publish_progress(task_id, &update).await?;

    Ok(())
}
```

```rust
pub enum RenderStage {
    Preparing,
    RenderingVideo,
    EncodingAudio,
    Muxing,
    Completed,
}
```

Progress updated every frame. `progress = frames_rendered as f64 / total_frames as f64`.

---

## Cancellation

The render server checks for cancellation by reading task status from KeyDB every ~30 frames:

```rust
pub async fn render_task(
    state: &RenderServerState,
    task_id: Ulid,
    project_id: Ulid,
    timeline: Timeline,
    settings: RenderSettings,
    media_paths: &HashMap<Ulid, PathBuf>,
) -> Result<PathBuf, RenderError> {
    tokio::task::spawn_blocking(move || {
        let mut decoder = FrameDecoder::new(...)?;
        let mut encoder = FrameEncoder::new(...)?;
        let gpu = GpuPipeline::new(...)?;

        for (frame_idx, frame_time) in frame_times.iter().enumerate() {
            // Check cancellation every 30 frames
            if frame_idx % 30 == 0 {
                let task = keydb_sync.get_task(task_id)?;
                if matches!(task.map(|t| t.status), Some(TaskStatus::Cancelling) | None) {
                    return Err(RenderError::Cancelled);
                }
            }

            let frame = decoder.decode_frame_at(*frame_time)?;
            let processed = gpu.process_frame(frame, ...)?;
            encoder.encode_frame(&processed)?;

            if frame_idx % 1 == 0 {
                report_progress_sync(keydb_sync, task_id, frame_idx as u64 + 1, total_frames, "rendering_video");
            }
        }

        encoder.finalize()?;
        Ok(output_path)
    }).await?
}
```

---

## Concurrency Rules

- **One render per project** at a time — enforced by the API server checking KeyDB before publishing to `stream:render` (not in-process RwLock)
- **One job at a time per render server instance** — the consumer loop processes one job, then reads the next
- Multiple render server instances can process different projects simultaneously via consumer groups
- Render runs on `tokio::spawn_blocking` (GPU-bound work)

---

## Audio Pipeline

Audio is processed separately from video:

1. For each timeline entry, extract the trimmed audio segment (from locally cached media file)
2. Resample all segments to a common format (48kHz stereo, if needed)
3. Apply crossfade at transition points (matching transition duration)
4. Encode to AAC and mux into the output MP4

```rust
pub fn mix_audio(
    timeline: &Timeline,
    media_paths: &HashMap<Ulid, PathBuf>,
    sample_rate: u32,
) -> Result<Vec<f32>, RenderError> {
    let mut output_pcm = Vec::new();

    for (i, entry) in timeline.entries.iter().enumerate() {
        let media_path = media_paths.get(&entry.media_id)
            .ok_or(RenderError::MediaNotCached(entry.media_id))?;
        let audio = extract_audio_segment(media_path, entry)?;

        if let Some(ref tr) = entry.transition_in {
            if i > 0 {
                // Crossfade with previous entry's tail
                crossfade_audio(&mut output_pcm, &audio, tr.duration_ms, sample_rate);
                continue;
            }
        }

        output_pcm.extend_from_slice(&audio);
    }

    Ok(output_pcm)
}
```

---

## Single-Frame Preview

Synchronous rendering of a single composited frame, returned as PNG. Served via HTTP by the render server ([spec 02](./02-rest-api.md#preview)).

### Frame Preview

Runs the full pipeline (decode → color convert → zoom → transition → subtitle composite) for one frame, then encodes to PNG instead of passing to NVENC.

```rust
pub async fn render_preview_frame(
    state: &RenderServerState,
    project_id: Ulid,
    time_ms: u64,
) -> Result<PreviewFrame, RenderError> {
    // 1. Read project meta + timeline from KeyDB
    let project = state.keydb.get_project_meta(project_id).await?
        .ok_or(AppError::ProjectNotFound(project_id))?;
    let timeline = state.keydb.get_timeline(project_id).await?
        .ok_or(AppError::EmptyTimeline)?;

    // 2. Resolve which entry and offset
    let (entry_index, entry, time_in_entry) = timeline.resolve_time(time_ms)?;

    // 3. Get media info and download from S3 (or cache)
    let media_info = state.keydb.get_media_info(entry.media_id).await?
        .ok_or(AppError::MediaNotFound { project_id, media_id: entry.media_id })?;
    let media_path = state.media_cache.get_or_download(&state.s3, &media_info.s3_key, entry.media_id).await?;

    // 4. Read analysis data from KeyDB
    let eye_data = state.keydb.get_eye_data(entry.media_id).await?;

    // 5. GPU pipeline (on blocking thread)
    let png_bytes = tokio::task::spawn_blocking(move || {
        let mut decoder = FrameDecoder::new(&media_path)?;
        let source_time = entry.trim_start_ms + time_in_entry;
        let frame = decoder.decode_frame_at(source_time)?;

        let rgba = gpu.nv12_to_rgba(&frame)?;
        let zoomed = gpu.apply_zoom(&rgba, entry, time_in_entry, &eye_data)?;

        let composited = if let Some(tr_state) = is_in_transition(&timeline, entry_index, time_in_entry) {
            // Handle transition with next entry
            let next_entry = &timeline.entries[tr_state.next_entry_index];
            let next_frame = decoder.decode_frame_at(next_entry.trim_start_ms + tr_state.time_in_next_ms)?;
            let next_rgba = gpu.nv12_to_rgba(&next_frame)?;
            let next_zoomed = gpu.apply_zoom(&next_rgba, next_entry, tr_state.time_in_next_ms, &eye_data)?;
            gpu.apply_transition(&zoomed, &next_zoomed, tr_state)?
        } else {
            zoomed
        };

        let with_subs = gpu.composite_subtitle(&composited, ...)?;
        let pixels = gpu.read_rgba_pixels(&with_subs)?;
        encode_rgba_to_png(&pixels, project.output.width, project.output.height)
    }).await??;

    Ok(PreviewFrame {
        png: png_bytes,
        timeline_time_ms: time_ms,
        entry_media_id: entry.media_id,
        entry_time_ms: time_in_entry,
    })
}
```

### Subtitle-Only Preview

Renders just the subtitle texture without decoding video or running the full GPU pipeline. Much faster — only CPU text rasterization.

```rust
pub async fn render_preview_subtitle(
    state: &RenderServerState,
    project_id: Ulid,
    time_ms: u64,
) -> Result<Option<SubtitlePreview>, RenderError> {
    // 1. Read project meta + timeline + speech data from KeyDB
    let project = state.keydb.get_project_meta(project_id).await?
        .ok_or(AppError::ProjectNotFound(project_id))?;
    let timeline = state.keydb.get_timeline(project_id).await?
        .ok_or(AppError::EmptyTimeline)?;

    let (_, entry, time_in_entry) = timeline.resolve_time(time_ms)?;
    let speech_data = state.keydb.get_speech_data(entry.media_id).await?
        .ok_or(AppError::SpeechAnalysisRequired(entry.media_id))?;

    // 2. Download project fonts from S3 if needed
    let fonts = state.keydb.list_fonts(project_id).await?;
    for font_info in &fonts {
        // Download font from S3 and load into subtitle renderer
    }

    // 3. CPU rasterization
    let settings = entry.subtitle_overrides
        .as_ref()
        .map(|o| project.subtitles.with_overrides(o))
        .unwrap_or_else(|| project.subtitles.clone());

    if !settings.enabled {
        return Ok(None);
    }

    let groups = group_words(&speech_data.segments_in_range(
        entry.trim_start_ms, entry.trim_end_ms
    ), settings.words_per_group);

    let source_time = entry.trim_start_ms + time_in_entry;
    let active_group = groups.iter().find(|g| source_time >= g.start_ms && source_time < g.end_ms);

    let group = match active_group {
        Some(g) => g,
        None => return Ok(None),
    };

    // Rasterize and return PNG
    // ... (same as before, see spec 07)

    Ok(Some(SubtitlePreview { ... }))
}
```

### Timeline Time Resolution

Shared helper to map absolute timeline time to an entry + offset:

```rust
impl Timeline {
    /// Resolve an absolute timeline time (ms) to (entry_index, entry, time_within_entry).
    pub fn resolve_time(&self, time_ms: u64) -> Result<(usize, &TimelineEntry, u64), RenderError> {
        let mut accumulated = 0u64;
        for (i, entry) in self.entries.iter().enumerate() {
            let duration = entry.duration_ms();
            if time_ms < accumulated + duration {
                return Ok((i, entry, time_ms - accumulated));
            }
            accumulated += duration;
        }
        Err(RenderError::TimeOutOfRange {
            requested_ms: time_ms,
            total_ms: accumulated,
        })
    }
}
```

---

## GPU Memory Management

### Buffer Allocation

Pre-allocate GPU buffers at render start:

| Buffer | Size | Count | Purpose |
|--------|------|-------|---------|
| Source frame (NV12) | `src_w * src_h * 1.5` | 2 | Double-buffer decode |
| Source frame (RGBA) | `src_w * src_h * 4` | 1 | After color convert |
| Output frame (RGBA) | `out_w * out_h * 4` | 1 | After zoom |
| Transition frame (RGBA) | `out_w * out_h * 4` | 1 | Second clip during transition |
| Subtitle texture (RGBA) | `out_w * subtitle_h * 4` | 1 | Subtitle overlay |
| Output frame (NV12) | `out_w * out_h * 1.5` | 1 | For NVENC |

For 1080x1920 output with 1920x1080 source: ~30 MB total GPU memory for the render pipeline. Well within any NVIDIA GPU's capacity.

### Buffer Lifecycle

```
Allocate all buffers
  │
  ├── For each frame:
  │     Decode → NV12 buffer (ping/pong)
  │     Convert → RGBA source buffer
  │     Zoom → RGBA output buffer
  │     (Transition → RGBA transition buffer)
  │     Subtitle → composite onto output buffer
  │     Convert → NV12 output buffer
  │     Encode
  │
  └── Free all buffers
```

---

## Partial Renders

When `entries` is specified in the render request, only those entries are included:

1. Filter timeline to specified media IDs
2. Maintain entry order from timeline
3. Handle transitions: if a transition references a non-included entry, skip that transition
4. Audio follows the same filtering

---

## Cross-References

- Inter-service protocol → [spec 09](./09-inter-service-protocol.md)
- Timeline data → [spec 04](./04-timeline-model.md)
- Analysis data for zoom → [spec 03](./03-analysis-pipeline.md)
- GPU shaders → [spec 06](./06-gpu-shaders.md)
- Subtitle rasterization → [spec 07](./07-subtitle-rendering.md)
- Per-service state / error handling → [spec 08](./08-error-handling-and-concurrency.md)
- API endpoints → [spec 02](./02-rest-api.md#render-server-port-3002)
