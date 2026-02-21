# 09 — Inter-Service Protocol

> Foundation for all inter-service communication. Referenced by all other specs.

## Architecture Overview

```
              ┌──────────┐
   Clients ──►│API Server│◄──── KeyDB ────►┌──────────────┐
              │ :3000    │                 │Render Server │
              └──────────┘                 │ :3002 (HTTP) │
                                           │ + stream     │
              ┌──────────────┐             │   consumers  │
   Clients ──►│Upload/Download│             └──────────────┘
              │Server :3001  │
              └──────┬───────┘
                     │
                   ┌─┴─┐
                   │S3 │
                   └───┘
```

Three services communicate exclusively through KeyDB (data + messaging) and S3 (blobs). No direct HTTP calls between services.

---

## Configuration

### Environment Variables

All services share these base variables:

| Variable | Required | Description |
|----------|----------|-------------|
| `KEYDB_URL` | yes | KeyDB connection URL, e.g. `redis://keydb:6379` |
| `S3_ENDPOINT` | yes | S3-compatible endpoint URL |
| `S3_BUCKET` | yes | Bucket name |
| `S3_ACCESS_KEY` | yes | S3 access key |
| `S3_SECRET_KEY` | yes | S3 secret key |
| `S3_REGION` | yes | S3 region (e.g. `us-east-1`) |

Per-service variables are documented in [spec 08](./08-error-handling-and-concurrency.md#server-configuration).

---

## KeyDB Data Model

### Key Naming Convention

All keys use colon-separated hierarchical naming:

```
project:{project_id}:meta          → JSON ProjectMeta
project:{project_id}:timeline      → JSON Timeline
project:{project_id}:media_order   → JSON Vec<Ulid>
media:{media_id}:info              → JSON MediaInfo
media:{media_id}:eyes              → JSON EyeTrackingData
media:{media_id}:speech            → JSON SpeechData
font:{project_id}:{filename}       → JSON FontInfo
render:{render_id}:info            → JSON RenderInfo
task:{task_id}                     → JSON TaskState
projects:index                     → JSON Vec<Ulid> (all project IDs)
```

### Value Schemas

#### `project:{project_id}:meta`

```json
{
  "id": "01JABC...",
  "name": "My Project",
  "created_at": "2025-06-15T12:00:00Z",
  "updated_at": "2025-06-15T14:30:00Z",
  "output": { "width": 1080, "height": 1920, "fps": 30 },
  "subtitles": { "...": "SubtitleSettings" }
}
```

Rust type: `ProjectMeta` (defined in [spec 01](./01-project-structure.md)).

#### `project:{project_id}:timeline`

```json
{
  "entries": [
    {
      "media_id": "01JABC...001",
      "trim_start_ms": 500,
      "trim_end_ms": 15000,
      "zoom_keyframes": [],
      "transition_in": null,
      "transition_out": null,
      "subtitle_overrides": null
    }
  ]
}
```

Rust type: `Timeline` (defined in [spec 04](./04-timeline-model.md)).

#### `project:{project_id}:media_order`

```json
["01JABC...001", "01JABC...002"]
```

Ordered list of media ULIDs defining playback order.

#### `media:{media_id}:info`

```json
{
  "id": "01JABC...001",
  "project_id": "01JABC...",
  "filename": "clip1.mp4",
  "duration_ms": 45000,
  "width": 1920,
  "height": 1080,
  "fps": 30.0,
  "has_audio": true,
  "size_bytes": 52428800,
  "s3_key": "projects/01JABC.../media/01JABC...001.mp4"
}
```

#### `media:{media_id}:eyes`

```json
{
  "media_id": "01JABC...001",
  "source_width": 1920,
  "source_height": 1080,
  "fps": 30.0,
  "frames": [
    {
      "frame_index": 0,
      "timestamp_ms": 0,
      "eyes": { "x": 960.5, "y": 340.2, "confidence": 0.97 }
    }
  ]
}
```

When eye tracking data exceeds 512 KB, `frames` is replaced with an S3 reference:

```json
{
  "media_id": "01JABC...001",
  "source_width": 1920,
  "source_height": 1080,
  "fps": 30.0,
  "frames_s3_key": "projects/01JABC.../analysis/01JABC...001.eyes.json"
}
```

The render server must check for `frames_s3_key` and download from S3 when present.

#### `media:{media_id}:speech`

```json
{
  "media_id": "01JABC...001",
  "language": "ru",
  "segments": [
    {
      "start_ms": 1200,
      "end_ms": 3400,
      "text": "Привет, сегодня мы поговорим",
      "words": [
        { "word": "Привет,", "start_ms": 1200, "end_ms": 1600 }
      ]
    }
  ]
}
```

#### `font:{project_id}:{filename}`

```json
{
  "filename": "MyFont.ttf",
  "family": "My Font",
  "weight": 400,
  "style": "normal",
  "s3_key": "projects/01JABC.../fonts/MyFont.ttf"
}
```

#### `render:{render_id}:info`

```json
{
  "render_id": "01JABC...R01",
  "project_id": "01JABC...",
  "task_id": "01JABC...T03",
  "status": "completed",
  "quality": "final",
  "created_at": "2025-06-15T14:00:00Z",
  "completed_at": "2025-06-15T14:05:00Z",
  "size_bytes": 104857600,
  "duration_ms": 45000,
  "s3_key": "projects/01JABC.../renders/01JABC...R01.mp4"
}
```

#### `task:{task_id}`

```json
{
  "task_id": "01JABC...T01",
  "project_id": "01JABC...",
  "type": "analysis",
  "status": "running",
  "progress": 0.45,
  "created_at": "2025-06-15T14:00:00Z",
  "updated_at": "2025-06-15T14:01:30Z",
  "result": null,
  "error": null
}
```

Status values: `"pending"`, `"running"`, `"completed"`, `"failed"`, `"cancelling"`.

### TTL Policy

- `task:{task_id}` — 24 hours TTL set upon reaching `completed` or `failed` status
- All other keys — no TTL (persistent until explicitly deleted)

### Secondary Indexes

KeyDB SETs for efficient lookups:

```
project:{project_id}:media_ids    → SET of media ULIDs
project:{project_id}:render_ids   → SET of render ULIDs
project:{project_id}:task_ids     → SET of task ULIDs
project:{project_id}:font_names   → SET of font filenames
```

---

## KeyDB Streams

Three streams for job dispatch:

### `stream:analysis`

API Server publishes, Render Server consumes.

```json
{
  "task_id": "01JABC...T01",
  "project_id": "01JABC...",
  "media_id": "01JABC...001",
  "types": ["eyes", "speech"]
}
```

### `stream:render`

API Server publishes, Render Server consumes.

```json
{
  "task_id": "01JABC...T03",
  "project_id": "01JABC...",
  "render_id": "01JABC...R01",
  "quality": "final",
  "entries": null
}
```

`entries` is `null` for full timeline, or `["01JABC...001", "01JABC...002"]` for partial renders.

### `stream:upload`

Upload Server publishes, API Server consumes. Notifies that a media file has been uploaded and probed.

```json
{
  "project_id": "01JABC...",
  "media_id": "01JABC...001",
  "event": "media_uploaded"
}
```

### Consumer Groups

| Stream | Consumer Group | Consumers |
|--------|---------------|-----------|
| `stream:analysis` | `analysis-workers` | Render server instances |
| `stream:render` | `render-workers` | Render server instances |
| `stream:upload` | `api-listeners` | API server instances |

### Stream Protocol

**Reading**: `XREADGROUP GROUP {group} {consumer_id} COUNT 1 BLOCK 5000 STREAMS {stream} >`

**Acknowledgment**: `XACK {stream} {group} {message_id}` after job completion.

**Pending recovery**: On startup, each consumer runs `XAUTOCLAIM {stream} {group} {consumer_id} 300000 0-0` to reclaim messages idle for > 5 minutes. This handles crashed workers.

**Consumer ID**: `{service_name}-{hostname}-{pid}`, e.g. `render-worker-gpu01-12345`.

---

## Pub/Sub Channels

For real-time event notification (not durable — missed messages are not retried).

### `events:task:{task_id}`

Progress updates during analysis/render:

```json
{
  "task_id": "01JABC...T01",
  "progress": 0.45,
  "stage": "rendering_video",
  "updated_at": "2025-06-15T14:01:30Z"
}
```

### `events:project:{project_id}`

Lifecycle events:

```json
{
  "event": "media_uploaded",
  "project_id": "01JABC...",
  "media_id": "01JABC...001",
  "timestamp": "2025-06-15T12:01:00Z"
}
```

Event types: `media_uploaded`, `analysis_completed`, `analysis_failed`, `render_completed`, `render_failed`.

---

## Rust Message Types

```rust
// crates/types/src/messages.rs

use serde::{Deserialize, Serialize};
use ulid::Ulid;

/// Job message published to KeyDB streams.
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum JobMessage {
    Analysis {
        task_id: Ulid,
        project_id: Ulid,
        media_id: Ulid,
        types: Vec<AnalysisType>,
    },
    Render {
        task_id: Ulid,
        project_id: Ulid,
        render_id: Ulid,
        quality: RenderQuality,
        /// None = full timeline, Some = subset of media IDs
        entries: Option<Vec<Ulid>>,
    },
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum AnalysisType {
    Eyes,
    Speech,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum RenderQuality {
    Preview,
    Final,
}

/// Event published to KeyDB pub/sub.
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "event", rename_all = "snake_case")]
pub enum ProjectEvent {
    MediaUploaded {
        project_id: Ulid,
        media_id: Ulid,
        timestamp: String,
    },
    AnalysisCompleted {
        project_id: Ulid,
        media_id: Ulid,
        task_id: Ulid,
        timestamp: String,
    },
    AnalysisFailed {
        project_id: Ulid,
        media_id: Ulid,
        task_id: Ulid,
        error: String,
        timestamp: String,
    },
    RenderCompleted {
        project_id: Ulid,
        render_id: Ulid,
        task_id: Ulid,
        timestamp: String,
    },
    RenderFailed {
        project_id: Ulid,
        render_id: Ulid,
        task_id: Ulid,
        error: String,
        timestamp: String,
    },
}

/// Progress update published to `events:task:{task_id}`.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TaskProgressUpdate {
    pub task_id: Ulid,
    pub progress: f64,
    pub stage: String,
    pub updated_at: String,
}

/// Upload completion event on `stream:upload`.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct UploadEvent {
    pub project_id: Ulid,
    pub media_id: Ulid,
    pub event: String,
}
```

---

## S3 Bucket Layout

```
{bucket}/
├── projects/
│   └── {project_id}/
│       ├── media/
│       │   ├── {media_id}.mp4
│       │   └── ...
│       ├── analysis/
│       │   ├── {media_id}.eyes.json     # overflow eye data (> 512KB)
│       │   └── ...
│       ├── fonts/
│       │   ├── MyFont.ttf
│       │   └── ...
│       └── renders/
│           ├── {render_id}.mp4
│           └── ...
```

### S3 Key Patterns

| Blob Type | S3 Key Pattern |
|-----------|---------------|
| Uploaded media | `projects/{project_id}/media/{media_id}.{ext}` |
| Eye data overflow | `projects/{project_id}/analysis/{media_id}.eyes.json` |
| Custom fonts | `projects/{project_id}/fonts/{filename}` |
| Rendered video | `projects/{project_id}/renders/{render_id}.mp4` |

---

## Storage Crate

`crates/storage/` provides typed abstractions over KeyDB and S3.

### KeyDbClient

```rust
// crates/storage/src/keydb.rs

use redis::aio::MultiplexedConnection;

pub struct KeyDbClient {
    conn: MultiplexedConnection,
}

impl KeyDbClient {
    pub async fn connect(url: &str) -> Result<Self, StorageError> {
        let client = redis::Client::open(url)?;
        let conn = client.get_multiplexed_async_connection().await?;
        Ok(Self { conn })
    }

    // --- Projects ---
    pub async fn get_project_meta(&mut self, project_id: Ulid) -> Result<Option<ProjectMeta>, StorageError>;
    pub async fn set_project_meta(&mut self, meta: &ProjectMeta) -> Result<(), StorageError>;
    pub async fn delete_project(&mut self, project_id: Ulid) -> Result<(), StorageError>;
    pub async fn list_project_ids(&mut self) -> Result<Vec<Ulid>, StorageError>;
    pub async fn add_project_id(&mut self, project_id: Ulid) -> Result<(), StorageError>;
    pub async fn remove_project_id(&mut self, project_id: Ulid) -> Result<(), StorageError>;

    // --- Media ---
    pub async fn get_media_info(&mut self, media_id: Ulid) -> Result<Option<MediaInfo>, StorageError>;
    pub async fn set_media_info(&mut self, info: &MediaInfo) -> Result<(), StorageError>;
    pub async fn delete_media_info(&mut self, media_id: Ulid) -> Result<(), StorageError>;
    pub async fn get_media_order(&mut self, project_id: Ulid) -> Result<Vec<Ulid>, StorageError>;
    pub async fn set_media_order(&mut self, project_id: Ulid, order: &[Ulid]) -> Result<(), StorageError>;
    pub async fn add_media_to_project(&mut self, project_id: Ulid, media_id: Ulid) -> Result<(), StorageError>;
    pub async fn remove_media_from_project(&mut self, project_id: Ulid, media_id: Ulid) -> Result<(), StorageError>;

    // --- Timeline ---
    pub async fn get_timeline(&mut self, project_id: Ulid) -> Result<Option<Timeline>, StorageError>;
    pub async fn set_timeline(&mut self, project_id: Ulid, timeline: &Timeline) -> Result<(), StorageError>;

    // --- Analysis ---
    pub async fn get_eye_data(&mut self, media_id: Ulid) -> Result<Option<EyeTrackingData>, StorageError>;
    pub async fn set_eye_data(&mut self, media_id: Ulid, data: &EyeTrackingData) -> Result<(), StorageError>;
    pub async fn get_speech_data(&mut self, media_id: Ulid) -> Result<Option<SpeechData>, StorageError>;
    pub async fn set_speech_data(&mut self, media_id: Ulid, data: &SpeechData) -> Result<(), StorageError>;

    // --- Fonts ---
    pub async fn get_font_info(&mut self, project_id: Ulid, filename: &str) -> Result<Option<FontInfo>, StorageError>;
    pub async fn set_font_info(&mut self, project_id: Ulid, info: &FontInfo) -> Result<(), StorageError>;
    pub async fn delete_font_info(&mut self, project_id: Ulid, filename: &str) -> Result<(), StorageError>;
    pub async fn list_fonts(&mut self, project_id: Ulid) -> Result<Vec<FontInfo>, StorageError>;

    // --- Renders ---
    pub async fn get_render_info(&mut self, render_id: Ulid) -> Result<Option<RenderInfo>, StorageError>;
    pub async fn set_render_info(&mut self, info: &RenderInfo) -> Result<(), StorageError>;
    pub async fn delete_render_info(&mut self, render_id: Ulid) -> Result<(), StorageError>;
    pub async fn list_render_ids(&mut self, project_id: Ulid) -> Result<Vec<Ulid>, StorageError>;
    pub async fn add_render_to_project(&mut self, project_id: Ulid, render_id: Ulid) -> Result<(), StorageError>;
    pub async fn remove_render_from_project(&mut self, project_id: Ulid, render_id: Ulid) -> Result<(), StorageError>;

    // --- Tasks ---
    pub async fn get_task(&mut self, task_id: Ulid) -> Result<Option<TaskState>, StorageError>;
    pub async fn set_task(&mut self, task: &TaskState) -> Result<(), StorageError>;
    pub async fn set_task_with_ttl(&mut self, task: &TaskState, ttl_secs: u64) -> Result<(), StorageError>;
    pub async fn list_project_tasks(&mut self, project_id: Ulid) -> Result<Vec<TaskState>, StorageError>;
    pub async fn add_task_to_project(&mut self, project_id: Ulid, task_id: Ulid) -> Result<(), StorageError>;

    // --- Streams ---
    pub async fn publish_job(&mut self, stream: &str, message: &JobMessage) -> Result<String, StorageError>;
    pub async fn read_job(&mut self, stream: &str, group: &str, consumer: &str) -> Result<Option<(String, JobMessage)>, StorageError>;
    pub async fn ack_job(&mut self, stream: &str, group: &str, message_id: &str) -> Result<(), StorageError>;
    pub async fn autoclaim_jobs(&mut self, stream: &str, group: &str, consumer: &str, min_idle_ms: u64) -> Result<Vec<(String, JobMessage)>, StorageError>;
    pub async fn ensure_consumer_group(&mut self, stream: &str, group: &str) -> Result<(), StorageError>;

    // --- Pub/Sub ---
    pub async fn publish_event(&mut self, channel: &str, event: &ProjectEvent) -> Result<(), StorageError>;
    pub async fn publish_progress(&mut self, task_id: Ulid, update: &TaskProgressUpdate) -> Result<(), StorageError>;

    // --- Atomic operations ---
    /// Check-and-set using WATCH/MULTI/EXEC for optimistic locking.
    pub async fn atomic_update<T, F>(&mut self, key: &str, f: F) -> Result<T, StorageError>
    where
        F: FnOnce(Option<String>) -> Result<(String, T), StorageError>;
}
```

### S3Client

```rust
// crates/storage/src/s3.rs

use aws_sdk_s3::Client as AwsS3Client;
use std::path::Path;

pub struct S3Client {
    client: AwsS3Client,
    bucket: String,
}

impl S3Client {
    pub async fn new(
        endpoint: &str,
        region: &str,
        access_key: &str,
        secret_key: &str,
        bucket: &str,
    ) -> Result<Self, StorageError>;

    /// Upload a file from local path to S3.
    pub async fn upload_file(&self, local_path: &Path, s3_key: &str) -> Result<(), StorageError>;

    /// Upload bytes directly to S3.
    pub async fn upload_bytes(&self, data: &[u8], s3_key: &str, content_type: &str) -> Result<(), StorageError>;

    /// Upload via S3 multipart (for large files).
    pub async fn create_multipart_upload(&self, s3_key: &str) -> Result<String, StorageError>;
    pub async fn upload_part(&self, s3_key: &str, upload_id: &str, part_number: i32, data: &[u8]) -> Result<String, StorageError>;
    pub async fn complete_multipart_upload(&self, s3_key: &str, upload_id: &str, parts: &[(i32, String)]) -> Result<(), StorageError>;
    pub async fn abort_multipart_upload(&self, s3_key: &str, upload_id: &str) -> Result<(), StorageError>;

    /// Download a file from S3 to local path.
    pub async fn download_to_file(&self, s3_key: &str, local_path: &Path) -> Result<(), StorageError>;

    /// Download bytes from S3.
    pub async fn download_bytes(&self, s3_key: &str) -> Result<Vec<u8>, StorageError>;

    /// Generate a presigned download URL.
    pub async fn presigned_download_url(&self, s3_key: &str, expires_secs: u64) -> Result<String, StorageError>;

    /// Delete an object from S3.
    pub async fn delete_object(&self, s3_key: &str) -> Result<(), StorageError>;

    /// Delete all objects with a given prefix (e.g. `projects/{project_id}/`).
    pub async fn delete_prefix(&self, prefix: &str) -> Result<(), StorageError>;

    /// Check if an object exists.
    pub async fn object_exists(&self, s3_key: &str) -> Result<bool, StorageError>;
}
```

---

## Temp Directory Convention

Services that process media files (render server, upload server) use a local temp directory:

```
{TEMP_DIR}/media/{project_id}/{media_id}.mp4
```

- `TEMP_DIR` defaults to system temp dir, configurable via `TEMP_DIR` env var.
- Files are cleaned up after job completion.
- On startup, each service cleans stale temp files from previous runs.

---

## Health Check

Each service exposes `GET /health`:

```json
{
  "service": "api-server",
  "status": "healthy",
  "keydb": "connected",
  "uptime_secs": 3600
}
```

Render server additionally reports:

```json
{
  "service": "render-server",
  "status": "healthy",
  "keydb": "connected",
  "s3": "connected",
  "gpu": "available",
  "models_loaded": true,
  "active_jobs": 0
}
```

Upload server:

```json
{
  "service": "upload-server",
  "status": "healthy",
  "keydb": "connected",
  "s3": "connected"
}
```

---

## Cross-References

- Storage crate usage → [spec 01](./01-project-structure.md)
- Per-service state → [spec 08](./08-error-handling-and-concurrency.md)
- API endpoint ownership → [spec 02](./02-rest-api.md)
- Analysis consumer → [spec 03](./03-analysis-pipeline.md)
- Render consumer → [spec 05](./05-render-pipeline.md)
