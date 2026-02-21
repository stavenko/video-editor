# 02 — REST API

> Complete API reference. Endpoints are split across three services. Depends on schemas from [spec 01](./01-project-structure.md) and inter-service protocol from [spec 09](./09-inter-service-protocol.md).

## Conventions

- Base path: `/api/v1`
- Content-Type: `application/json` (except file uploads: `multipart/form-data`, downloads: `application/octet-stream`)
- IDs: ULID strings, 26 characters
- Timestamps: RFC 3339 (UTC)
- Async operations return a `task_id` for polling
- All list endpoints return arrays (no pagination — project count is small)

## Error Format

Every error response follows this schema:

```json
{
  "error": {
    "code": "MEDIA_NOT_FOUND",
    "message": "Media file 01JABC...001 does not exist in project 01JABC...DEF"
  }
}
```

HTTP status codes:
| Status | When |
|--------|------|
| 400 | Invalid request body, bad parameters |
| 404 | Project, media, render, or task not found |
| 409 | Conflicting operation (render already in progress) |
| 422 | Validation error (invalid timeline, bad keyframes) |
| 500 | Internal server error |
| 503 | Service unavailable (KeyDB/S3/GPU down) |

Error codes are SCREAMING_SNAKE_CASE strings. Full enum in [spec 08](./08-error-handling-and-concurrency.md#error-codes).

---

# API Server (port 3000)

Project/timeline/subtitle CRUD, analysis/render triggers, task polling. All data in KeyDB.

---

## Projects

### `POST /api/v1/projects`

Create a new project.

**Request:**
```json
{
  "name": "My Video"
}
```

**Response (201):**
```json
{
  "id": "01JABC...",
  "name": "My Video",
  "created_at": "2025-06-15T12:00:00Z",
  "updated_at": "2025-06-15T12:00:00Z",
  "output": { "width": 1080, "height": 1920, "fps": 30 }
}
```

**Side effects:** creates `project:{id}:meta`, `project:{id}:media_order` (empty), `project:{id}:timeline` (empty entries) in KeyDB. Adds project ID to `projects:index`.

### `GET /api/v1/projects`

List all projects.

**Response (200):**
```json
[
  {
    "id": "01JABC...",
    "name": "My Video",
    "created_at": "2025-06-15T12:00:00Z",
    "updated_at": "2025-06-15T14:30:00Z",
    "media_count": 3
  }
]
```

### `GET /api/v1/projects/:project_id`

Get full project details.

**Response (200):**
```json
{
  "id": "01JABC...",
  "name": "My Video",
  "created_at": "2025-06-15T12:00:00Z",
  "updated_at": "2025-06-15T14:30:00Z",
  "output": { "width": 1080, "height": 1920, "fps": 30 },
  "subtitles": { "...": "see SubtitleSettings" }
}
```

Media order is read from `project:{id}:media_order` in KeyDB.

### `PATCH /api/v1/projects/:project_id`

Update project metadata.

**Request (partial):**
```json
{
  "name": "Renamed Project",
  "output": { "width": 1080, "height": 1920, "fps": 60 }
}
```

**Response (200):** Full project object.

### `DELETE /api/v1/projects/:project_id`

Delete project and all associated data (KeyDB keys + S3 objects).

**Response (204):** No content.

**Side effects:** see cleanup procedure in [spec 08](./08-error-handling-and-concurrency.md#project-deletion-api-server).

---

## Media

### `GET /api/v1/projects/:project_id/media`

List all media files in playback order. Reads `media_order` from KeyDB, then fetches each `media:{id}:info`.

**Response (200):**
```json
[
  {
    "id": "01JABC...001",
    "filename": "clip1.mp4",
    "duration_ms": 45000,
    "width": 1920,
    "height": 1080,
    "fps": 30.0,
    "has_audio": true,
    "size_bytes": 52428800,
    "s3_key": "projects/01JABC.../media/01JABC...001.mp4"
  }
]
```

### `GET /api/v1/projects/:project_id/media/:media_id`

Get single media info.

**Response (200):** Same as item in list above.

### `PUT /api/v1/projects/:project_id/media/order`

Reorder media files.

**Request:**
```json
{
  "media_order": ["01JABC...002", "01JABC...001"]
}
```

**Response (200):**
```json
{
  "media_order": ["01JABC...002", "01JABC...001"]
}
```

Fails with 422 if the provided list doesn't match exactly the set of existing media IDs.

**Side effects:** updates `project:{id}:media_order` in KeyDB. Reorders entries in `project:{id}:timeline` to match.

### `DELETE /api/v1/projects/:project_id/media/:media_id`

Delete a media file. Removes from `media_order`, deletes associated analysis data, timeline entry, and S3 media object.

**Response (204):** No content.

**Side effects:** removes `media:{id}:info`, `media:{id}:eyes`, `media:{id}:speech` from KeyDB. Deletes S3 object. Updates timeline.

---

## Analysis

### `POST /api/v1/projects/:project_id/media/:media_id/analyze`

Trigger analysis (eye detection + speech-to-text) for a single media file.

**Request (optional):**
```json
{
  "types": ["eyes", "speech"]
}
```

If `types` is omitted, runs both. Can specify one to run only that analysis.

**Response (202):**
```json
{
  "task_id": "01JABC...T01",
  "status": "pending",
  "types": ["eyes", "speech"]
}
```

**Side effects:** creates `task:{task_id}` in KeyDB, publishes `JobMessage::Analysis` to `stream:analysis`.

### `POST /api/v1/projects/:project_id/analyze`

Trigger analysis for **all** media in the project.

**Response (202):**
```json
{
  "task_id": "01JABC...T02",
  "status": "pending",
  "media_ids": ["01JABC...001", "01JABC...002"]
}
```

**Side effects:** creates task in KeyDB, publishes one `JobMessage::Analysis` per media file to `stream:analysis`.

### `GET /api/v1/projects/:project_id/media/:media_id/analysis`

Get analysis status summary. Reads `media:{id}:eyes` and `media:{id}:speech` from KeyDB.

**Response (200):**
```json
{
  "media_id": "01JABC...001",
  "eyes": {
    "status": "completed",
    "frame_count": 1350,
    "frames_with_eyes": 1280
  },
  "speech": {
    "status": "completed",
    "segment_count": 12,
    "total_speech_ms": 38000
  }
}
```

Status values: `"not_started"`, `"pending"`, `"running"`, `"completed"`, `"failed"`.

### `GET /api/v1/projects/:project_id/media/:media_id/analysis/eyes`

Full eye tracking data. Reads from `media:{id}:eyes` in KeyDB. If data is stored in S3 (overflow), fetches from S3.

**Response (200):** `EyeTrackingData` JSON as defined in [spec 09](./09-inter-service-protocol.md#mediamedia_ideyes).

### `GET /api/v1/projects/:project_id/media/:media_id/analysis/speech`

Full speech data. Reads from `media:{id}:speech` in KeyDB.

**Response (200):** `SpeechData` JSON as defined in [spec 09](./09-inter-service-protocol.md#mediamedia_idspeech).

### `GET /api/v1/projects/:project_id/media/:media_id/analysis/auto-trim`

Calculate suggested trim points from speech boundaries. Computed on-demand from speech data in KeyDB.

**Response (200):**
```json
{
  "media_id": "01JABC...001",
  "suggested_trim_start_ms": 800,
  "suggested_trim_end_ms": 42500,
  "speech_start_ms": 1200,
  "speech_end_ms": 42000,
  "padding_ms": 400
}
```

Returns 404 if speech analysis hasn't been run yet.

---

## Timeline

### `GET /api/v1/projects/:project_id/timeline`

Get the full timeline. Reads from `project:{id}:timeline` in KeyDB.

**Response (200):**
```json
{
  "entries": [
    {
      "media_id": "01JABC...001",
      "trim_start_ms": 500,
      "trim_end_ms": 15000,
      "zoom_keyframes": [
        {
          "time_ms": 0,
          "target": "eyes",
          "zoom_factor": 1.5,
          "easing": "ease_in_out"
        }
      ],
      "transition_in": null,
      "transition_out": {
        "type": "dissolve",
        "duration_ms": 500
      },
      "subtitle_overrides": null
    }
  ],
  "total_duration_ms": 14500
}
```

### `PUT /api/v1/projects/:project_id/timeline`

Replace the entire timeline.

**Request:** Full timeline object (same schema as GET response, without `total_duration_ms`).

**Response (200):** Full timeline with computed `total_duration_ms`.

**Side effects:** writes to `project:{id}:timeline` in KeyDB.

### `PATCH /api/v1/projects/:project_id/timeline/entries/:media_id`

Update a single timeline entry.

**Request (partial):**
```json
{
  "trim_start_ms": 1000,
  "trim_end_ms": 12000
}
```

**Response (200):** Updated entry.

### `PUT /api/v1/projects/:project_id/timeline/entries/:media_id/zoom`

Set zoom keyframes for a timeline entry.

**Request:**
```json
{
  "keyframes": [
    {
      "time_ms": 0,
      "target": "eyes",
      "zoom_factor": 1.0,
      "easing": "linear"
    },
    {
      "time_ms": 3000,
      "target": "eyes",
      "zoom_factor": 2.0,
      "easing": "ease_in_out"
    },
    {
      "time_ms": 5000,
      "target": { "x": 0.5, "y": 0.3 },
      "zoom_factor": 1.5,
      "easing": "ease_out"
    }
  ]
}
```

**Response (200):** Updated entry.

### `PUT /api/v1/projects/:project_id/timeline/entries/:media_id/transition`

Set transitions for a timeline entry.

**Request:**
```json
{
  "transition_in": { "type": "fade_from_black", "duration_ms": 300 },
  "transition_out": { "type": "dissolve", "duration_ms": 500 }
}
```

**Response (200):** Updated entry.

---

## Subtitles

### `GET /api/v1/projects/:project_id/subtitles`

Get project-level subtitle settings. Reads from `project:{id}:meta` in KeyDB.

**Response (200):** `SubtitleSettings` object.

### `PUT /api/v1/projects/:project_id/subtitles`

Update project-level subtitle settings.

**Request:** Full `SubtitleSettings` object.

**Response (200):** Updated settings.

### `PATCH /api/v1/projects/:project_id/subtitles`

Partially update subtitle settings.

**Request (partial):**
```json
{
  "font_size": 72.0,
  "word_animation": "karaoke"
}
```

**Response (200):** Full updated settings.

---

## Fonts

### `GET /api/v1/projects/:project_id/fonts`

List uploaded fonts. Reads font entries from `project:{id}:font_names` SET in KeyDB.

**Response (200):**
```json
[
  {
    "filename": "MyFont.ttf",
    "family": "My Font",
    "weight": 400,
    "style": "normal"
  }
]
```

### `DELETE /api/v1/projects/:project_id/fonts/:filename`

Delete an uploaded font. Removes KeyDB entry and S3 object.

**Response (204):** No content.

---

## Renders

### `POST /api/v1/projects/:project_id/renders`

Start a render.

**Request (optional):**
```json
{
  "quality": "final",
  "entries": ["01JABC...001", "01JABC...002"]
}
```

- `quality`: `"preview"` (fast, lower quality) or `"final"` (production, default).
- `entries`: optional subset of media IDs to render. If omitted, renders full timeline.

**Response (202):**
```json
{
  "render_id": "01JABC...R01",
  "task_id": "01JABC...T03",
  "status": "pending",
  "quality": "final"
}
```

Returns 409 if a render is already in progress for this project.

**Side effects:** creates `task:{task_id}` and `render:{render_id}:info` in KeyDB. Publishes `JobMessage::Render` to `stream:render`. Checks for active renders via KeyDB before publishing.

### `GET /api/v1/projects/:project_id/renders`

List all renders. Reads render IDs from `project:{id}:render_ids`, fetches each `render:{id}:info`.

**Response (200):**
```json
[
  {
    "render_id": "01JABC...R01",
    "task_id": "01JABC...T03",
    "status": "completed",
    "quality": "final",
    "created_at": "2025-06-15T14:00:00Z",
    "completed_at": "2025-06-15T14:05:00Z",
    "size_bytes": 104857600,
    "duration_ms": 45000,
    "s3_key": "projects/01JABC.../renders/01JABC...R01.mp4"
  }
]
```

### `GET /api/v1/projects/:project_id/renders/:render_id`

Get render details.

**Response (200):** Single render object as above.

### `DELETE /api/v1/projects/:project_id/renders/:render_id`

Delete a rendered file. Removes KeyDB entry and S3 object.

**Response (204):** No content.

---

## Tasks (Async Operations)

### `GET /api/v1/tasks/:task_id`

Poll task status. Reads from `task:{task_id}` in KeyDB.

**Response (200):**
```json
{
  "task_id": "01JABC...T01",
  "type": "analysis",
  "status": "running",
  "progress": 0.45,
  "created_at": "2025-06-15T14:00:00Z",
  "updated_at": "2025-06-15T14:01:30Z",
  "result": null,
  "error": null
}
```

Fields:
- `type`: `"analysis"` | `"render"`
- `status`: `"pending"` | `"running"` | `"completed"` | `"failed"` | `"cancelling"`
- `progress`: `0.0` to `1.0`, `null` if not started
- `result`: type-specific result on completion, `null` otherwise
- `error`: error object on failure, `null` otherwise

### `GET /api/v1/projects/:project_id/tasks`

List all tasks for a project. Reads task IDs from `project:{id}:task_ids` SET.

**Response (200):** Array of task objects.

### `GET /health`

Health check for the API server.

**Response (200):**
```json
{
  "service": "api-server",
  "status": "healthy",
  "keydb": "connected",
  "uptime_secs": 3600
}
```

---

## API Server Axum Router

```rust
// crates/api-server/src/router.rs

pub fn build_api_router(state: Arc<ApiServerState>) -> Router {
    Router::new()
        // Health
        .route("/health", get(health_check))
        // Projects
        .route("/api/v1/projects", post(create_project).get(list_projects))
        .route("/api/v1/projects/:project_id",
            get(get_project).patch(update_project).delete(delete_project))
        // Media (listing/info/reorder/delete only — uploads go to upload-server)
        .route("/api/v1/projects/:project_id/media",
            get(list_media))
        .route("/api/v1/projects/:project_id/media/:media_id",
            get(get_media).delete(delete_media))
        .route("/api/v1/projects/:project_id/media/order",
            put(reorder_media))
        // Analysis
        .route("/api/v1/projects/:project_id/media/:media_id/analyze",
            post(analyze_media))
        .route("/api/v1/projects/:project_id/analyze",
            post(analyze_all))
        .route("/api/v1/projects/:project_id/media/:media_id/analysis",
            get(get_analysis_summary))
        .route("/api/v1/projects/:project_id/media/:media_id/analysis/eyes",
            get(get_eye_data))
        .route("/api/v1/projects/:project_id/media/:media_id/analysis/speech",
            get(get_speech_data))
        .route("/api/v1/projects/:project_id/media/:media_id/analysis/auto-trim",
            get(get_auto_trim))
        // Timeline
        .route("/api/v1/projects/:project_id/timeline",
            get(get_timeline).put(replace_timeline))
        .route("/api/v1/projects/:project_id/timeline/entries/:media_id",
            patch(update_entry))
        .route("/api/v1/projects/:project_id/timeline/entries/:media_id/zoom",
            put(set_zoom))
        .route("/api/v1/projects/:project_id/timeline/entries/:media_id/transition",
            put(set_transition))
        // Subtitles
        .route("/api/v1/projects/:project_id/subtitles",
            get(get_subtitles).put(set_subtitles).patch(patch_subtitles))
        // Fonts (listing/delete only — uploads go to upload-server)
        .route("/api/v1/projects/:project_id/fonts",
            get(list_fonts))
        .route("/api/v1/projects/:project_id/fonts/:filename",
            delete(delete_font))
        // Renders
        .route("/api/v1/projects/:project_id/renders",
            post(start_render).get(list_renders))
        .route("/api/v1/projects/:project_id/renders/:render_id",
            get(get_render).delete(delete_render))
        // Tasks
        .route("/api/v1/tasks/:task_id", get(get_task))
        .route("/api/v1/projects/:project_id/tasks", get(list_project_tasks))
        .with_state(state)
}
```

---

# Upload/Download Server (port 3001)

Media upload to S3 (with probing), font upload to S3, render download from S3.

---

## Media Upload

### `POST /api/v1/projects/:project_id/media/upload`

Upload a media file. Stores in S3, probes with ffprobe, writes `MediaInfo` to KeyDB, creates default `TimelineEntry`.

**Request:** `multipart/form-data`
- Field `file`: video file (MP4, MOV, MKV, WebM)

**Response (201):**
```json
{
  "id": "01JABC...001",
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

**Side effects:**
1. Uploads file to S3 at `projects/{project_id}/media/{media_id}.{ext}`
2. Probes media file with ffprobe (via rsmpeg) to extract metadata
3. Writes `media:{id}:info` to KeyDB
4. Appends media ID to `project:{project_id}:media_order` in KeyDB
5. Adds media ID to `project:{project_id}:media_ids` SET
6. Creates default `TimelineEntry` and appends to `project:{project_id}:timeline`
7. Publishes `UploadEvent` to `stream:upload`

### `POST /api/v1/projects/:project_id/media/upload/init`

Initiate chunked multipart upload for large files.

**Request:**
```json
{
  "filename": "large-clip.mp4",
  "size_bytes": 2147483648
}
```

**Response (200):**
```json
{
  "media_id": "01JABC...003",
  "upload_id": "s3-multipart-upload-id",
  "part_size": 10485760
}
```

### `POST /api/v1/projects/:project_id/media/upload/part`

Upload a single part of a chunked upload.

**Request:** `multipart/form-data`
- Field `data`: binary chunk
- Query params: `media_id`, `upload_id`, `part_number`

**Response (200):**
```json
{
  "part_number": 1,
  "etag": "\"abc123...\""
}
```

### `POST /api/v1/projects/:project_id/media/upload/complete`

Complete a chunked upload.

**Request:**
```json
{
  "media_id": "01JABC...003",
  "upload_id": "s3-multipart-upload-id",
  "parts": [
    { "part_number": 1, "etag": "\"abc123...\"" },
    { "part_number": 2, "etag": "\"def456...\"" }
  ]
}
```

**Response (201):** Same as single-file upload response (MediaInfo with probe results).

**Side effects:** Same as single-file upload (complete S3 multipart, probe, write KeyDB, update timeline).

---

## Font Upload

### `POST /api/v1/projects/:project_id/fonts/upload`

Upload a custom font.

**Request:** `multipart/form-data`
- Field `file`: font file (TTF, OTF, WOFF2)

**Response (201):**
```json
{
  "filename": "MyFont.ttf",
  "family": "My Font",
  "weight": 400,
  "style": "normal"
}
```

**Side effects:**
1. Uploads font to S3 at `projects/{project_id}/fonts/{filename}`
2. Probes font using `font-kit` to extract family/weight/style
3. Writes `font:{project_id}:{filename}` to KeyDB
4. Adds filename to `project:{project_id}:font_names` SET

---

## Render Download

### `GET /api/v1/projects/:project_id/renders/:render_id/download`

Download rendered file. Generates a presigned S3 URL and redirects, or streams the file directly from S3.

**Response (200):** `application/octet-stream` with `Content-Disposition: attachment; filename="render.mp4"`.

Alternatively, **Response (302):** redirect to presigned S3 URL.

---

## Health Check

### `GET /health`

**Response (200):**
```json
{
  "service": "upload-server",
  "status": "healthy",
  "keydb": "connected",
  "s3": "connected"
}
```

---

## Upload Server Axum Router

```rust
// crates/upload-server/src/router.rs

pub fn build_upload_router(state: Arc<UploadServerState>) -> Router {
    Router::new()
        // Health
        .route("/health", get(health_check))
        // Media upload
        .route("/api/v1/projects/:project_id/media/upload",
            post(upload_media))
        .route("/api/v1/projects/:project_id/media/upload/init",
            post(init_chunked_upload))
        .route("/api/v1/projects/:project_id/media/upload/part",
            post(upload_part))
        .route("/api/v1/projects/:project_id/media/upload/complete",
            post(complete_chunked_upload))
        // Font upload
        .route("/api/v1/projects/:project_id/fonts/upload",
            post(upload_font))
        // Render download
        .route("/api/v1/projects/:project_id/renders/:render_id/download",
            get(download_render))
        .with_state(state)
}
```

---

# Render Server (port 3002)

Preview endpoints (served via HTTP). Analysis and render jobs are consumed from KeyDB streams (not exposed as HTTP endpoints).

---

## Preview

Synchronous single-frame rendering for visual inspection. No task/polling — the response is the image itself.

### `GET /api/v1/projects/:project_id/preview/frame`

Render a fully composited frame (decode + zoom + transition + subtitles) at a given timeline time and return it as a PNG image.

**Query parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `time_ms` | u64 | yes | Time position in the timeline (milliseconds from start) |

**Response (200):** `image/png`

Binary PNG image at the project's output resolution (`output.width` x `output.height`).

**Response headers:**
```
Content-Type: image/png
X-Timeline-Time-Ms: 3500
X-Entry-Media-Id: 01JABC...001
X-Entry-Time-Ms: 3000
```

The `X-Entry-*` headers indicate which media entry the frame belongs to and the time offset within that entry.

**Data flow:** reads project meta, timeline, and analysis data from KeyDB. Downloads media from S3 (or uses local cache). Runs full GPU pipeline. Returns PNG.

**Errors:**
- 404 if `time_ms` exceeds `total_duration_ms`
- 404 if project has no media / empty timeline
- 503 if GPU is not available

### `GET /api/v1/projects/:project_id/preview/subtitle`

Render only the subtitle texture at a given timeline time. Returns a PNG with transparent background — just the text, background shape, and any active word animation state.

**Query parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `time_ms` | u64 | yes | Time position in the timeline (milliseconds from start) |

**Response (200):** `image/png`

RGBA PNG image of the subtitle texture. Dimensions vary based on text content and settings. Transparent where no subtitle content exists.

**Response headers:**
```
Content-Type: image/png
X-Timeline-Time-Ms: 3500
X-Subtitle-Position-X: 108
X-Subtitle-Position-Y: 1440
X-Subtitle-Text: "сегодня мы поговорим"
X-Subtitle-Group-Start-Ms: 1650
X-Subtitle-Group-End-Ms: 3400
```

Returns **204 No Content** if no subtitle is active at the requested time (gap between speech groups, or subtitles disabled).

**Data flow:** reads project meta, timeline, speech data from KeyDB. Downloads fonts from S3 if needed. CPU rasterization only (no GPU required for subtitle-only preview).

**Errors:**
- 404 if speech analysis hasn't been run for the media at this time position
- 404 if `time_ms` exceeds `total_duration_ms`

---

## Health Check

### `GET /health`

**Response (200):**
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

---

## Render Server Axum Router

```rust
// crates/render-server/src/router.rs

pub fn build_render_router(state: Arc<RenderServerState>) -> Router {
    Router::new()
        // Health
        .route("/health", get(health_check))
        // Preview
        .route("/api/v1/projects/:project_id/preview/frame",
            get(preview_frame))
        .route("/api/v1/projects/:project_id/preview/subtitle",
            get(preview_subtitle))
        .with_state(state)
}
```

Note: analysis and render jobs are not HTTP endpoints. They are consumed from `stream:analysis` and `stream:render` via XREADGROUP in background consumer loops. See [spec 03](./03-analysis-pipeline.md) and [spec 05](./05-render-pipeline.md).

---

## Endpoint Ownership Summary

| Endpoint | Service | Notes |
|----------|---------|-------|
| `POST /api/v1/projects` | API Server | |
| `GET /api/v1/projects` | API Server | |
| `GET /api/v1/projects/:id` | API Server | |
| `PATCH /api/v1/projects/:id` | API Server | |
| `DELETE /api/v1/projects/:id` | API Server | |
| `GET /api/v1/projects/:id/media` | API Server | |
| `GET /api/v1/projects/:id/media/:mid` | API Server | |
| `PUT /api/v1/projects/:id/media/order` | API Server | |
| `DELETE /api/v1/projects/:id/media/:mid` | API Server | |
| `POST /api/v1/projects/:id/media/upload` | Upload Server | |
| `POST /api/v1/projects/:id/media/upload/init` | Upload Server | |
| `POST /api/v1/projects/:id/media/upload/part` | Upload Server | |
| `POST /api/v1/projects/:id/media/upload/complete` | Upload Server | |
| `POST /api/v1/projects/:id/media/:mid/analyze` | API Server | publishes to stream |
| `POST /api/v1/projects/:id/analyze` | API Server | publishes to stream |
| `GET /api/v1/projects/:id/media/:mid/analysis` | API Server | |
| `GET /api/v1/projects/:id/media/:mid/analysis/eyes` | API Server | |
| `GET /api/v1/projects/:id/media/:mid/analysis/speech` | API Server | |
| `GET /api/v1/projects/:id/media/:mid/analysis/auto-trim` | API Server | |
| `GET /api/v1/projects/:id/timeline` | API Server | |
| `PUT /api/v1/projects/:id/timeline` | API Server | |
| `PATCH /api/v1/projects/:id/timeline/entries/:mid` | API Server | |
| `PUT /api/v1/projects/:id/timeline/entries/:mid/zoom` | API Server | |
| `PUT /api/v1/projects/:id/timeline/entries/:mid/transition` | API Server | |
| `GET /api/v1/projects/:id/subtitles` | API Server | |
| `PUT /api/v1/projects/:id/subtitles` | API Server | |
| `PATCH /api/v1/projects/:id/subtitles` | API Server | |
| `GET /api/v1/projects/:id/fonts` | API Server | |
| `DELETE /api/v1/projects/:id/fonts/:filename` | API Server | |
| `POST /api/v1/projects/:id/fonts/upload` | Upload Server | |
| `POST /api/v1/projects/:id/renders` | API Server | publishes to stream |
| `GET /api/v1/projects/:id/renders` | API Server | |
| `GET /api/v1/projects/:id/renders/:rid` | API Server | |
| `DELETE /api/v1/projects/:id/renders/:rid` | API Server | |
| `GET /api/v1/projects/:id/renders/:rid/download` | Upload Server | |
| `GET /api/v1/tasks/:tid` | API Server | |
| `GET /api/v1/projects/:id/tasks` | API Server | |
| `GET /api/v1/projects/:id/preview/frame` | Render Server | |
| `GET /api/v1/projects/:id/preview/subtitle` | Render Server | |
| `GET /health` | All three | per-service response |

---

## Cross-References

- Inter-service protocol (KeyDB keys, streams, S3) → [spec 09](./09-inter-service-protocol.md)
- Project/timeline schemas → [spec 01](./01-project-structure.md), [spec 04](./04-timeline-model.md)
- Analysis pipeline details → [spec 03](./03-analysis-pipeline.md)
- Render pipeline details → [spec 05](./05-render-pipeline.md)
- Error codes and per-service state → [spec 08](./08-error-handling-and-concurrency.md)
- Subtitle rendering → [spec 07](./07-subtitle-rendering.md)
