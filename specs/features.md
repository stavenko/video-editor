# Features

> Ordered list of user stories covering the entire system. Completing all features produces fully functional API Server, Upload Server, and Render Server.

## Dependency Legend

Each feature lists `Depends on:` — features that must be complete before work begins. Features with no dependencies can start immediately.

---

## F-01: Shared Types Crate

**As a** developer building any service,
**I want** a `crates/types` crate with all shared data structures and error types,
**so that** all three services use identical type definitions for serialization, validation, and error handling.

**Scope:**
- Cargo workspace root `Cargo.toml` with all workspace dependencies
- `crates/types/Cargo.toml`
- `ProjectMeta`, `OutputSettings`, `MediaInfo`, `RenderInfo`
- `Timeline`, `TimelineEntry`, `ZoomKeyframe`, `ZoomTarget`, `Transition`, `TransitionType`, `EasingType`
- `SubtitleSettings`, `SubtitleOverrides`, `WordAnimation`, `SubtitleAnimation`
- `EyeTrackingData`, `EyeFrameData`, `EyePoint`, `SpeechData`, `SpeechSegment`, `WordTiming`
- `FontInfo`
- `TaskState`, `TaskType`, `TaskStatus`, `TaskError`
- `AppError` enum with all variants (including `KeyDb`, `S3`, `S3UploadFailed`, `ServiceUnavailable`, `JobTimeout`, `JobAlreadyClaimed`)
- `AppError::status_and_code()` mapping function
- `JobMessage` (Analysis/Render), `ProjectEvent`, `TaskProgressUpdate`, `UploadEvent`
- ULID helper `new_id()`
- `Default` impls (e.g. `OutputSettings::default()`, `TimelineEntry::default_for_media()`)

**Depends on:** nothing

**Testing criteria:**
- [ ] `cargo build -p types` compiles with zero warnings
- [ ] All types round-trip through `serde_json`: serialize then deserialize produces equal value (unit tests for every top-level type)
- [ ] `AppError::status_and_code()` returns correct `(status, code)` for every variant (table-driven unit test)
- [ ] `TimelineEntry::duration_ms()` returns `trim_end_ms - trim_start_ms`
- [ ] `Timeline::total_duration_ms()` sums all entry durations
- [ ] `TimelineEntry::default_for_media(id, 5000)` produces entry with `trim_start_ms=0, trim_end_ms=5000`, empty keyframes, no transitions
- [ ] `JobMessage` serde uses `"type"` tag: `{"type":"analysis",...}` and `{"type":"render",...}`
- [ ] `ZoomTarget` serde: `"eyes"` string and `{"x":0.5,"y":0.3}` object both deserialize correctly

---

## F-02: Storage Crate — KeyDB Client

**As a** service developer,
**I want** a `crates/storage` crate with a `KeyDbClient` providing typed methods for all KeyDB operations,
**so that** services never write raw Redis commands and all key naming is centralized.

**Scope:**
- `crates/storage/Cargo.toml` depending on `types` and `redis`
- `KeyDbClient` struct with `connect(url)` constructor
- Project methods: `get_project_meta`, `set_project_meta`, `delete_project`, `list_project_ids`, `add_project_id`, `remove_project_id`
- Media methods: `get_media_info`, `set_media_info`, `delete_media_info`, `get_media_order`, `set_media_order`, `add_media_to_project`, `remove_media_from_project`
- Timeline methods: `get_timeline`, `set_timeline`
- Analysis methods: `get_eye_data`, `set_eye_data`, `get_speech_data`, `set_speech_data`
- Font methods: `get_font_info`, `set_font_info`, `delete_font_info`, `list_fonts`
- Render methods: `get_render_info`, `set_render_info`, `delete_render_info`, `list_render_ids`, `add_render_to_project`, `remove_render_from_project`
- Task methods: `get_task`, `set_task`, `set_task_with_ttl`, `list_project_tasks`, `add_task_to_project`
- Stream methods: `publish_job`, `read_job`, `ack_job`, `autoclaim_jobs`, `ensure_consumer_group`
- Pub/Sub methods: `publish_event`, `publish_progress`
- Atomic operations: `atomic_update` (WATCH/MULTI/EXEC)
- `StorageError` type with `From<redis::RedisError>` and `From<serde_json::Error>`

**Depends on:** F-01

**Testing criteria:**
- [ ] `cargo build -p storage` compiles
- [ ] Integration test with a real KeyDB instance (or testcontainers): `set_project_meta` then `get_project_meta` returns the same value
- [ ] `list_project_ids` returns empty vec on fresh DB, then returns `[id]` after `add_project_id`
- [ ] `set_media_order` then `get_media_order` preserves order
- [ ] `set_task_with_ttl(task, 1)` causes `get_task` to return `None` after 2 seconds
- [ ] `publish_job` to a stream, then `read_job` from same stream with consumer group returns the message
- [ ] `ack_job` removes message from pending list
- [ ] `autoclaim_jobs` reclaims messages that have been idle (simulate by publishing, reading without ack, waiting, then autoclaiming)
- [ ] `atomic_update` retries on concurrent modification (simulate with two concurrent updates)
- [ ] `delete_project` removes `project:{id}:meta`, `project:{id}:timeline`, `project:{id}:media_order`
- [ ] Key naming is correct: spot-check that `set_project_meta(ulid)` writes to `project:{ulid}:meta`

---

## F-03: Storage Crate — S3 Client

**As a** service developer,
**I want** an `S3Client` abstraction in the `storage` crate,
**so that** services can upload, download, and delete blobs without writing raw AWS SDK calls.

**Scope:**
- `S3Client` struct with `new(endpoint, region, access_key, secret_key, bucket)` constructor
- `upload_file(local_path, s3_key)` — upload a file
- `upload_bytes(data, s3_key, content_type)` — upload raw bytes
- `create_multipart_upload(s3_key)` — initiate multipart
- `upload_part(s3_key, upload_id, part_number, data)` — upload chunk
- `complete_multipart_upload(s3_key, upload_id, parts)` — finalize
- `abort_multipart_upload(s3_key, upload_id)` — cancel
- `download_to_file(s3_key, local_path)` — download to disk
- `download_bytes(s3_key)` — download to memory
- `presigned_download_url(s3_key, expires_secs)` — generate presigned URL
- `delete_object(s3_key)` — delete single object
- `delete_prefix(prefix)` — delete all objects with prefix
- `object_exists(s3_key)` — check existence

**Depends on:** F-01

**Testing criteria:**
- [ ] `cargo build -p storage` compiles
- [ ] Integration test with MinIO (or testcontainers): `upload_bytes` then `download_bytes` returns identical data
- [ ] `upload_file` then `download_to_file` produces identical file (compare SHA-256)
- [ ] `delete_object` then `object_exists` returns false
- [ ] `delete_prefix("test/")` removes all objects starting with `test/`
- [ ] Multipart flow: `create_multipart_upload` → `upload_part` x3 → `complete_multipart_upload`, then `download_bytes` returns correct data
- [ ] `abort_multipart_upload` cancels an in-progress upload (no partial object left)
- [ ] `presigned_download_url` generates a URL that can be fetched to download the object
- [ ] `object_exists` returns true for uploaded objects, false for non-existent keys

---

## F-04: API Server — Project CRUD

**As a** user,
**I want** to create, list, view, update, and delete video editing projects,
**so that** I can organize my work into separate projects.

**Scope:**
- `crates/api-server` binary scaffolding: `main.rs`, `config.rs` (`ApiServerConfig::from_env()`), `state.rs` (`ApiServerState`), `router.rs`, logging setup
- `POST /api/v1/projects` — creates `project:{id}:meta`, `project:{id}:media_order`, `project:{id}:timeline`, adds to `projects:index`
- `GET /api/v1/projects` — lists all projects with `media_count`
- `GET /api/v1/projects/:project_id` — full project details
- `PATCH /api/v1/projects/:project_id` — partial update (name, output settings)
- `DELETE /api/v1/projects/:project_id` — removes all KeyDB keys and S3 objects
- `GET /health` — returns `{"service":"api-server","status":"healthy","keydb":"connected",...}`
- Error handling: `IntoResponse` for `AppError`
- CORS middleware (tower-http)
- Graceful shutdown (SIGTERM/SIGINT)

**Depends on:** F-01, F-02, F-03

**Testing criteria:**
- [ ] `POST /api/v1/projects` with `{"name":"Test"}` returns 201 with a valid ULID id and default output settings (1080x1920, 30fps)
- [ ] `POST /api/v1/projects` with `{}` (no name) returns 400 with `PROJECT_NAME_REQUIRED`
- [ ] `GET /api/v1/projects` returns array including the created project
- [ ] `GET /api/v1/projects/:id` returns full project with output and subtitles fields
- [ ] `GET /api/v1/projects/nonexistent` returns 404 with `PROJECT_NOT_FOUND`
- [ ] `PATCH /api/v1/projects/:id` with `{"name":"New"}` updates name, returns full project
- [ ] `PATCH /api/v1/projects/:id` with `{"output":{"width":720,"height":1280,"fps":60}}` updates output settings
- [ ] `DELETE /api/v1/projects/:id` returns 204
- [ ] After `DELETE`, `GET /api/v1/projects/:id` returns 404
- [ ] After `DELETE`, `GET /api/v1/projects` no longer includes the deleted project
- [ ] `GET /health` returns 200 with `"keydb":"connected"`
- [ ] Server starts with `API_BIND=0.0.0.0:3000` and `KEYDB_URL` env vars
- [ ] Server shuts down gracefully on SIGTERM (logs "Received SIGTERM", closes listener)

---

## F-05: Upload Server — Media Upload (Single File)

**As a** user,
**I want** to upload a video file to a project,
**so that** I can use it in my video edit.

**Scope:**
- `crates/upload-server` binary scaffolding: `main.rs`, `config.rs` (`UploadServerConfig::from_env()`), `state.rs` (`UploadServerState`), `router.rs`, logging, graceful shutdown
- `POST /api/v1/projects/:project_id/media/upload` — multipart/form-data, field `file`
  - Upload file to S3 at `projects/{project_id}/media/{media_id}.{ext}`
  - Probe media with ffprobe (rsmpeg) — extract duration, resolution, fps, has_audio, codec info
  - Write `media:{id}:info` to KeyDB
  - Append to `project:{project_id}:media_order`
  - Add to `project:{project_id}:media_ids` SET
  - Create default `TimelineEntry`, append to `project:{project_id}:timeline`
  - Publish `UploadEvent` to `stream:upload`
  - Return `MediaInfo` (201)
- `GET /health`
- `crates/ffmpeg/Cargo.toml` and `probe.rs` module (ffprobe via rsmpeg)
- File format validation (MP4, MOV, MKV, WebM)
- File size limit enforcement (`UPLOAD_MAX_FILE_SIZE`)

**Depends on:** F-01, F-02, F-03

**Testing criteria:**
- [ ] Upload a valid MP4 file → returns 201 with correct `duration_ms`, `width`, `height`, `fps`, `has_audio`, `s3_key`
- [ ] After upload, `media:{id}:info` exists in KeyDB with matching fields
- [ ] After upload, `project:{project_id}:media_order` includes the new media id
- [ ] After upload, `project:{project_id}:timeline` includes a default entry with `trim_start_ms=0, trim_end_ms=duration_ms`
- [ ] The file is retrievable from S3 at the returned `s3_key` and matches the original
- [ ] Upload a non-video file (e.g. `.txt`) → returns 400 `UNSUPPORTED_FORMAT`
- [ ] Upload to nonexistent project → returns 404 `PROJECT_NOT_FOUND`
- [ ] Upload file exceeding `UPLOAD_MAX_FILE_SIZE` → returns 400
- [ ] Uploading two files to the same project creates two entries in `media_order` in upload order
- [ ] `GET /health` returns 200 with `"s3":"connected"` and `"keydb":"connected"`

---

## F-06: API Server — Media Listing, Info, Reorder, Delete

**As a** user,
**I want** to list, inspect, reorder, and remove media files in my project,
**so that** I can manage the clips that make up my video.

**Scope:**
- `GET /api/v1/projects/:project_id/media` — reads `media_order` from KeyDB, fetches each `media:{id}:info`, returns ordered array
- `GET /api/v1/projects/:project_id/media/:media_id` — returns single `MediaInfo`
- `PUT /api/v1/projects/:project_id/media/order` — validates provided IDs match existing set, updates `media_order` and reorders timeline entries to match
- `DELETE /api/v1/projects/:project_id/media/:media_id` — removes from `media_order`, deletes `media:{id}:info`, `media:{id}:eyes`, `media:{id}:speech` from KeyDB, deletes S3 media object, removes entry from timeline

**Depends on:** F-04, F-05

**Testing criteria:**
- [ ] After uploading 3 files, `GET .../media` returns 3 items in upload order
- [ ] `GET .../media/:id` for each uploaded file returns correct `MediaInfo`
- [ ] `GET .../media/nonexistent` returns 404 `MEDIA_NOT_FOUND`
- [ ] `PUT .../media/order` with reversed IDs → `GET .../media` returns reversed order
- [ ] `PUT .../media/order` with missing ID returns 422 `MEDIA_ORDER_MISMATCH`
- [ ] `PUT .../media/order` with extra ID returns 422 `MEDIA_ORDER_MISMATCH`
- [ ] After reorder, `GET .../timeline` entries are in the new order
- [ ] `DELETE .../media/:id` returns 204
- [ ] After delete, `GET .../media` no longer includes the deleted file
- [ ] After delete, S3 object at the media's `s3_key` no longer exists
- [ ] After delete, timeline no longer contains entry for the deleted media

---

## F-07: API Server — Timeline CRUD

**As a** user,
**I want** to view and edit the timeline (trim points, zoom, transitions) for my project,
**so that** I can control how each clip is cropped, zoomed, and connected.

**Scope:**
- `GET /api/v1/projects/:project_id/timeline` — returns timeline with computed `total_duration_ms`
- `PUT /api/v1/projects/:project_id/timeline` — replaces entire timeline with validation
- `PATCH /api/v1/projects/:project_id/timeline/entries/:media_id` — partial update of single entry
- `PUT /api/v1/projects/:project_id/timeline/entries/:media_id/zoom` — replace zoom keyframes
- `PUT /api/v1/projects/:project_id/timeline/entries/:media_id/transition` — replace transitions
- Full validation: trim ranges, keyframe ordering, keyframe time bounds, zoom_factor range (1.0-5.0), ZoomTarget Point range (0.0-1.0), transition duration bounds, matching transitions between adjacent entries

**Depends on:** F-06

**Testing criteria:**
- [ ] `GET .../timeline` after uploading 2 files returns 2 default entries with correct total_duration_ms
- [ ] `PATCH .../timeline/entries/:mid` with `{"trim_start_ms":1000,"trim_end_ms":5000}` updates that entry, `total_duration_ms` recalculated
- [ ] `PATCH` with `trim_start_ms >= trim_end_ms` returns 422 `TIMELINE_VALIDATION`
- [ ] `PATCH` with `trim_end_ms > media duration` returns 422 `TIMELINE_VALIDATION`
- [ ] `PUT .../timeline/entries/:mid/zoom` with valid ascending keyframes succeeds, returns updated entry
- [ ] `PUT .../zoom` with non-ascending `time_ms` returns 422 `INVALID_ZOOM_KEYFRAME`
- [ ] `PUT .../zoom` with `zoom_factor=6.0` returns 422 `INVALID_ZOOM_KEYFRAME`
- [ ] `PUT .../zoom` with `zoom_factor=0.5` returns 422 `INVALID_ZOOM_KEYFRAME`
- [ ] `PUT .../zoom` with `target: {"x":1.5}` returns 422 `INVALID_ZOOM_KEYFRAME`
- [ ] `PUT .../zoom` with `target: "eyes"` succeeds
- [ ] `PUT .../transition` with valid dissolve (500ms) succeeds
- [ ] `PUT .../transition` with `duration_ms=0` returns 422 `INVALID_TRANSITION`
- [ ] `PUT .../transition` with duration exceeding entry duration returns 422 `INVALID_TRANSITION`
- [ ] `PUT .../timeline` replacing entire timeline validates all entries and returns updated timeline with `total_duration_ms`
- [ ] `PUT .../timeline` with `media_id` not in project returns 422 `TIMELINE_VALIDATION`

---

## F-08: API Server — Subtitle Settings

**As a** user,
**I want** to configure subtitle appearance (font, size, color, position, animation style),
**so that** auto-generated subtitles match my visual brand.

**Scope:**
- `GET /api/v1/projects/:project_id/subtitles` — reads from `project:{id}:meta`
- `PUT /api/v1/projects/:project_id/subtitles` — full replace
- `PATCH /api/v1/projects/:project_id/subtitles` — partial update
- Validation: font_size > 0, font_weight 100-900 (multiples of 100), position_y 0.0-1.0, max_width_fraction 0.1-1.0, words_per_group >= 1, stroke_width >= 0

**Depends on:** F-04

**Testing criteria:**
- [ ] `GET .../subtitles` returns default subtitle settings
- [ ] `PUT .../subtitles` with full object replaces all fields, returns 200
- [ ] `PATCH .../subtitles` with `{"font_size":72.0}` updates only that field
- [ ] `PATCH` with `font_size=0` returns 422
- [ ] `PATCH` with `font_weight=150` returns 422 (not multiple of 100)
- [ ] `PATCH` with `position_y=1.5` returns 422
- [ ] `PATCH` with `words_per_group=0` returns 422
- [ ] `PATCH` with `word_animation:"karaoke"` succeeds and persists
- [ ] After `PUT`, `GET` returns the new settings

---

## F-09: Upload Server — Font Upload

**As a** user,
**I want** to upload custom fonts to my project,
**so that** subtitles can use my brand fonts instead of system defaults.

**Scope:**
- `POST /api/v1/projects/:project_id/fonts/upload` — multipart/form-data, field `file` (TTF, OTF, WOFF2)
  - Upload font to S3 at `projects/{project_id}/fonts/{filename}`
  - Probe font using `font-kit` to extract family, weight, style
  - Write `font:{project_id}:{filename}` to KeyDB
  - Add filename to `project:{project_id}:font_names` SET
  - Return `FontInfo` (201)

**Depends on:** F-04, F-05 (upload server scaffolding)

**Testing criteria:**
- [ ] Upload a valid TTF → returns 201 with correct `family`, `weight`, `style`
- [ ] Font is stored in S3 at `projects/{pid}/fonts/{filename}`
- [ ] `font:{pid}:{filename}` key exists in KeyDB with correct metadata
- [ ] Filename added to `project:{pid}:font_names` SET
- [ ] Upload invalid file (e.g. `.png`) → returns 400 `INVALID_FONT`
- [ ] Upload to nonexistent project → returns 404

---

## F-10: API Server — Font Listing and Deletion

**As a** user,
**I want** to list and delete fonts in my project,
**so that** I can manage which fonts are available for subtitles.

**Scope:**
- `GET /api/v1/projects/:project_id/fonts` — reads font names from SET, fetches each `font:{pid}:{filename}`
- `DELETE /api/v1/projects/:project_id/fonts/:filename` — removes from KeyDB and deletes S3 object

**Depends on:** F-09

**Testing criteria:**
- [ ] After uploading 2 fonts, `GET .../fonts` returns 2 items with correct family/weight/style
- [ ] `DELETE .../fonts/:filename` returns 204
- [ ] After delete, `GET .../fonts` no longer includes the deleted font
- [ ] After delete, S3 object at `projects/{pid}/fonts/{filename}` no longer exists
- [ ] `DELETE .../fonts/nonexistent` returns 404 `FONT_NOT_FOUND`

---

## F-11: API Server — Task Management and Analysis Trigger

**As a** user,
**I want** to trigger media analysis (eye detection + speech-to-text) and poll the task status,
**so that** I know when analysis is done and can use the results.

**Scope:**
- `POST /api/v1/projects/:project_id/media/:media_id/analyze` — creates `task:{task_id}` in KeyDB (status=pending), publishes `JobMessage::Analysis` to `stream:analysis`, returns 202 with `task_id`
- `POST /api/v1/projects/:project_id/analyze` — same but for all media in the project
- `GET /api/v1/tasks/:task_id` — reads `task:{task_id}` from KeyDB
- `GET /api/v1/projects/:project_id/tasks` — reads task IDs from SET, returns all tasks
- Task creation logic: generate ULID, build `TaskState`, write to KeyDB, add to project's task_ids SET

**Depends on:** F-04, F-06

**Testing criteria:**
- [ ] `POST .../analyze` returns 202 with valid `task_id` and `"status":"pending"`
- [ ] After trigger, `task:{task_id}` exists in KeyDB with `status=pending`
- [ ] After trigger, `stream:analysis` contains a message with the correct `task_id`, `project_id`, `media_id`, `types`
- [ ] `GET /api/v1/tasks/:task_id` returns the task with all fields
- [ ] `GET /api/v1/tasks/nonexistent` returns 404 `TASK_NOT_FOUND`
- [ ] `GET .../projects/:pid/tasks` returns array including the created task
- [ ] `POST .../analyze` for all media (project-level) creates task and publishes messages for each media file
- [ ] `POST .../analyze` with `{"types":["speech"]}` only includes `"speech"` in the job message

---

## F-12: API Server — Render Trigger and Render CRUD

**As a** user,
**I want** to start a render, list renders, check render status, download renders, and delete renders,
**so that** I can produce and manage final video output.

**Scope:**
- `POST /api/v1/projects/:project_id/renders` — checks no active render (via KeyDB tasks), creates `render:{render_id}:info` and `task:{task_id}`, publishes `JobMessage::Render` to `stream:render`, returns 202
- `GET /api/v1/projects/:project_id/renders` — lists all renders
- `GET /api/v1/projects/:project_id/renders/:render_id` — single render info
- `DELETE /api/v1/projects/:project_id/renders/:render_id` — removes KeyDB entry and S3 object
- One-render-per-project enforcement

**Depends on:** F-07, F-11

**Testing criteria:**
- [ ] `POST .../renders` with `{"quality":"final"}` returns 202 with `render_id`, `task_id`, `"status":"pending"`
- [ ] `render:{render_id}:info` exists in KeyDB with `status=pending`
- [ ] `stream:render` contains a message with correct `task_id`, `project_id`, `render_id`, `quality`
- [ ] `POST .../renders` when a render is already pending/running returns 409 `RENDER_ALREADY_IN_PROGRESS`
- [ ] `POST .../renders` with empty timeline returns 422 `EMPTY_TIMELINE`
- [ ] `GET .../renders` returns array including the created render
- [ ] `GET .../renders/:render_id` returns full render info
- [ ] `DELETE .../renders/:render_id` returns 204
- [ ] After delete, `GET .../renders` no longer includes the deleted render
- [ ] `POST .../renders` with `{"entries":["id1","id2"]}` includes the entries in the stream message

---

## F-13: API Server — Analysis Results and Auto-Trim

**As a** user,
**I want** to view analysis results (eye tracking data, speech data) and get auto-trim suggestions,
**so that** I can see what the analysis found and apply smart trim points.

**Scope:**
- `GET .../analysis` — returns summary (status, frame_count, segment_count) by checking KeyDB for `media:{id}:eyes` and `media:{id}:speech`
- `GET .../analysis/eyes` — returns full `EyeTrackingData` (handles S3 redirect for overflow data)
- `GET .../analysis/speech` — returns full `SpeechData`
- `GET .../analysis/auto-trim` — computes trim suggestion from speech data (400ms padding, clamped to duration)

**Depends on:** F-11

**Testing criteria:**
- [ ] Before analysis: `GET .../analysis` returns `"eyes":{"status":"not_started"},"speech":{"status":"not_started"}`
- [ ] After writing mock eye data to KeyDB: `GET .../analysis/eyes` returns the data
- [ ] After writing mock speech data to KeyDB: `GET .../analysis/speech` returns the data
- [ ] `GET .../analysis/speech` for media with no speech data returns 404
- [ ] `GET .../analysis/auto-trim` with speech data `[{start_ms:1200, end_ms:42000}]` and padding 400ms returns `suggested_trim_start_ms=800, suggested_trim_end_ms=42400`
- [ ] `GET .../analysis/auto-trim` clamps to media duration (e.g. speech at end of clip)
- [ ] `GET .../analysis/auto-trim` with no speech data returns 404
- [ ] When eye data has `frames_s3_key` (S3 redirect), `GET .../analysis/eyes` fetches from S3 and returns the full frame array
- [ ] `GET .../analysis` summary correctly reports `frame_count` and `frames_with_eyes` counts

---

## F-14: Upload Server — Chunked Media Upload

**As a** user,
**I want** to upload large video files in chunks,
**so that** uploads can survive network interruptions and handle files larger than server memory.

**Scope:**
- `POST .../media/upload/init` — creates media ID, initiates S3 multipart upload, returns `media_id`, `upload_id`, `part_size`
- `POST .../media/upload/part` — uploads a single chunk to S3 multipart, returns `part_number` and `etag`
- `POST .../media/upload/complete` — completes S3 multipart, probes media, writes all KeyDB data (same as single-file upload), returns `MediaInfo`

**Depends on:** F-05

**Testing criteria:**
- [ ] `POST .../upload/init` with `{"filename":"big.mp4","size_bytes":100000}` returns 200 with `media_id`, `upload_id`, `part_size`
- [ ] `POST .../upload/part` with binary data and correct `part_number` returns 200 with `etag`
- [ ] `POST .../upload/complete` with correct parts list returns 201 with valid `MediaInfo`
- [ ] After completion, file is downloadable from S3 and matches original
- [ ] After completion, `media:{id}:info` exists in KeyDB
- [ ] After completion, timeline has a new default entry
- [ ] Uploading multiple parts in parallel (out of order) still produces correct file after completion
- [ ] Incomplete upload (init + some parts, no complete) does not create MediaInfo in KeyDB

---

## F-15: Upload Server — Render Download

**As a** user,
**I want** to download a completed render,
**so that** I can save or distribute the final video.

**Scope:**
- `GET /api/v1/projects/:project_id/renders/:render_id/download` — reads `render:{render_id}:info` from KeyDB for `s3_key`, generates presigned S3 URL (or streams directly), returns file with `Content-Disposition: attachment`

**Depends on:** F-12 (render info in KeyDB), F-03 (S3 presigned URLs)

**Testing criteria:**
- [ ] After writing mock render info to KeyDB (with `s3_key`) and uploading a dummy file to that S3 key: `GET .../download` returns 200 with the file content
- [ ] Response includes `Content-Disposition: attachment; filename="render.mp4"`
- [ ] `GET .../download` for nonexistent render returns 404
- [ ] `GET .../download` for render with `status != completed` returns 404 (no file yet)

---

## F-16: GPU Context and Shader Pipeline Setup

**As a** developer building the render server,
**I want** a `crates/gpu` crate that initializes wgpu, loads all WGSL shaders, and creates compute pipelines,
**so that** the render pipeline and preview endpoints can run GPU operations.

**Scope:**
- `crates/gpu/Cargo.toml` depending on `types` and `wgpu`
- `GpuContext::new()` — create wgpu adapter, device, queue
- Load and compile all WGSL shaders from `shaders/` directory
- Create compute pipelines: `nv12_to_rgba`, `rgba_to_nv12`, `zoom`, `dissolve`, `fade_black`, `slide`, `wipe`, `subtitle_composite`
- `GpuBuffers::new(device, src_w, src_h, out_w, out_h)` — allocate all GPU buffers
- Color conversion dispatchers: `nv12_to_rgba_gpu()`, `rgba_to_nv12_gpu()`
- Zoom dispatcher: `execute_zoom_shader()`
- Transition dispatchers: `execute_dissolve()`, `execute_fade_black()`, `execute_slide()`, `execute_wipe()`
- Subtitle composite dispatcher: `execute_composite()`
- `GpuError` type

**Depends on:** F-01

**Testing criteria:**
- [ ] `GpuContext::new()` succeeds on a machine with Vulkan support (or falls back to software adapter for CI)
- [ ] All shaders compile without errors
- [ ] `GpuBuffers::new(device, 1920, 1080, 1080, 1920)` allocates all buffers without error
- [ ] Color conversion round-trip: generate known RGBA pixel data → `rgba_to_nv12_gpu` → `nv12_to_rgba_gpu` → output matches input (within rounding tolerance)
- [ ] Zoom shader with `zoom_factor=1.0` and center `(0.5, 0.5)` produces output identical to input (at output resolution)
- [ ] Zoom shader with `zoom_factor=2.0` produces a cropped and scaled result
- [ ] Dissolve shader with `t=0.0` produces frame A, `t=1.0` produces frame B, `t=0.5` produces 50/50 blend
- [ ] Fade-to-black shader with `t=1.0` produces all-black frame
- [ ] Subtitle composite with fully transparent subtitle texture produces unchanged frame
- [ ] Subtitle composite with opaque subtitle texture blends correctly at specified position

---

## F-17: FFmpeg Decode/Encode (rsmpeg)

**As a** developer building the render server,
**I want** a `crates/ffmpeg` crate wrapping rsmpeg for hardware-accelerated video decode (NVDEC) and encode (NVENC), plus audio extraction,
**so that** the render pipeline can decode source frames and encode the final video.

**Scope:**
- `crates/ffmpeg/Cargo.toml` depending on `types` and `rsmpeg`
- `FrameDecoder::new(path, hw_device_ctx)` — open media file with NVDEC
- `FrameDecoder::decode_frame_at(timestamp_ms)` — seek and decode specific frame to GPU memory (NV12 surface)
- `FrameEncoder::new(output_path, settings)` — create NVENC output (H.264, configurable bitrate/preset)
- `FrameEncoder::encode_frame(gpu_frame)` — encode one NV12 frame
- `FrameEncoder::finalize()` — write MP4 trailer
- Audio extraction: `extract_audio_segment(path, trim_start, trim_end)` → PCM f32
- Audio resampling: `resample_audio(pcm, from_rate, to_rate)` → resampled PCM
- Crossfade: `apply_crossfade(audio_a, audio_b, duration_ms, sample_rate)`
- AAC encoding and muxing into MP4

**Depends on:** F-01

**Testing criteria:**
- [ ] `FrameDecoder::new` opens a test MP4 file without error
- [ ] `decode_frame_at(0)` returns the first frame (correct resolution)
- [ ] `decode_frame_at(duration/2)` returns a frame at the midpoint
- [ ] `FrameEncoder::new` creates output file
- [ ] Encoding 10 decoded frames produces a valid MP4 (ffprobe confirms duration, resolution)
- [ ] `extract_audio_segment` with trim produces PCM of correct duration
- [ ] `resample_audio` from 44100 to 16000 produces correct sample count
- [ ] `apply_crossfade` produces smooth transition (no clicks, correct duration)
- [ ] Final muxed MP4 has both video and audio streams (verify with ffprobe)

---

## F-18: Analysis Crate — Eye Detection (SCRFD)

**As a** developer building the render server,
**I want** a `crates/analysis` crate with SCRFD-based eye detection,
**so that** the analysis pipeline can find eye positions in video frames.

**Scope:**
- `crates/analysis/Cargo.toml` depending on `types`, `ffmpeg`, `ort`
- `EyeDetector::new(model_path)` — load SCRFD ONNX model with CUDA EP
- `EyeDetector::detect(frame_rgb, width, height)` — returns `Option<EyePoint>`
- Preprocessing: letterbox resize to 640x640, normalize to [0,1]
- Post-processing: NMS, select largest face, extract eye keypoints
- `eye_center(left_eye, right_eye, confidence)` — compute center from keypoints
- Multi-face handling: select face with largest bounding box area
- Scale coordinates back to original resolution

**Depends on:** F-01, F-17

**Testing criteria:**
- [ ] `EyeDetector::new` loads the ONNX model without error (requires model file)
- [ ] `detect` on a frame with a visible face returns `Some(EyePoint)` with reasonable coordinates
- [ ] `detect` on a frame with no face returns `None`
- [ ] `detect` on a frame with two faces returns the eye center of the larger face
- [ ] Returned coordinates are in source frame space (not 640x640 model space)
- [ ] `eye_center` computes midpoint correctly: `((lx+rx)/2, (ly+ry)/2)`
- [ ] Processing a 1920x1080 frame completes without error

---

## F-19: Analysis Crate — Speech-to-Text (Whisper)

**As a** developer building the render server,
**I want** Whisper-based speech recognition in the analysis crate,
**so that** the analysis pipeline can transcribe spoken audio with word-level timestamps.

**Scope:**
- `SpeechRecognizer::new(model_path)` — load Whisper GGML model
- `transcribe(audio_pcm, sample_rate)` — returns `SpeechData` with segments and word-level timestamps
- Configuration: Russian language, greedy sampling, token timestamps enabled, no_speech_threshold=0.6
- Audio extraction integration: use ffmpeg crate to extract and resample to 16kHz mono f32

**Depends on:** F-01, F-17

**Testing criteria:**
- [ ] `SpeechRecognizer::new` loads the Whisper model without error (requires model file)
- [ ] Transcribing an audio clip with clear Russian speech returns non-empty `segments`
- [ ] Each segment has `start_ms < end_ms` and non-empty `text`
- [ ] Word-level timestamps are present and monotonically increasing
- [ ] Each word's `start_ms >= segment.start_ms` and `end_ms <= segment.end_ms`
- [ ] Silent audio returns empty segments (or no-speech segments are filtered)
- [ ] Audio with no speech returns empty `SpeechData.segments`

---

## F-20: Render Server — Analysis Consumer

**As a** user who triggered media analysis,
**I want** the render server to pick up my analysis job, run eye detection and speech-to-text, and store results in KeyDB,
**so that** I can view analysis results via the API server.

**Scope:**
- `crates/render-server` binary scaffolding: `main.rs`, `config.rs` (`RenderServerConfig::from_env()`), `state.rs` (`RenderServerState`), `router.rs`, startup (load models, init GPU, init media cache), graceful shutdown
- `analysis_consumer_loop(state, shutdown)` — XREADGROUP from `stream:analysis`, process jobs
- On startup: `ensure_consumer_group`, `autoclaim_jobs` for recovery
- Consumer ID format: `render-worker-{hostname}-{pid}`
- `process_analysis_job`:
  - Update task status → running
  - Download media from S3 (via media cache)
  - Run eye detection on all frames, store `media:{id}:eyes` in KeyDB
  - Run speech-to-text, store `media:{id}:speech` in KeyDB
  - Handle large eye data (>512KB → upload to S3, store redirect)
  - Report progress to KeyDB + pub/sub
  - Finalize task (completed/failed, 24h TTL)
  - Publish `ProjectEvent::AnalysisCompleted` or `AnalysisFailed`
  - XACK message
- Eye detection and speech run concurrently (`tokio::spawn_blocking`)
- Error handling: model not available, corrupt media, no audio track, CUDA OOM, S3 failure

**Depends on:** F-02, F-03, F-16, F-17, F-18, F-19

**Testing criteria:**
- [ ] Render server starts, creates consumer groups `analysis-workers` and `render-workers`
- [ ] Publishing a `JobMessage::Analysis` to `stream:analysis` gets consumed by the render server
- [ ] After processing, `task:{task_id}` status is `completed` in KeyDB
- [ ] `media:{media_id}:eyes` contains valid eye tracking data in KeyDB
- [ ] `media:{media_id}:speech` contains valid speech data in KeyDB
- [ ] Progress updates appear in `task:{task_id}` (progress field > 0 at some point during processing)
- [ ] `ProjectEvent::AnalysisCompleted` is published to `events:project:{project_id}`
- [ ] Stream message is ACK'd (no longer in pending list)
- [ ] For media with no audio: speech analysis is skipped, eyes still processed, task completes
- [ ] For corrupt media: task fails with appropriate error code in KeyDB
- [ ] If eye data >512KB: data is uploaded to S3, KeyDB contains `frames_s3_key` reference
- [ ] On render server restart: pending messages from crashed previous instance are reclaimed via XAUTOCLAIM

---

## F-21: Render Server — Render Consumer (Full Video Render)

**As a** user who triggered a render,
**I want** the render server to pick up my render job, composite all timeline entries into a video, and upload it to S3,
**so that** I can download the final rendered video.

**Scope:**
- `render_consumer_loop(state, shutdown)` — XREADGROUP from `stream:render`, process jobs
- `process_render_job`:
  - Update task → running
  - Read project meta, timeline, analysis data from KeyDB
  - Download all media files from S3 (via media cache)
  - For each output frame: decode → NV12→RGBA → zoom → transition → subtitle → RGBA→NV12 → encode
  - Zoom: resolve `ZoomTarget` (eyes data from KeyDB or fixed point), interpolate keyframes with easing
  - Transitions: detect overlap region, decode both entries, run transition shader
  - Subtitles: group words, rasterize via cosmic-text, apply word animations, composite via GPU
  - Audio: extract trimmed segments, resample, apply crossfades at transition points, encode to AAC
  - Mux audio + video to MP4
  - Upload to S3 at `projects/{pid}/renders/{rid}.mp4`
  - Update `render:{render_id}:info` with `status=completed`, `s3_key`, `size_bytes`, `duration_ms`
  - Finalize task (24h TTL)
  - Publish `ProjectEvent::RenderCompleted`
  - XACK message
  - Cleanup temp files
- Progress: update every frame
- Cancellation: check task status from KeyDB every ~30 frames

**Depends on:** F-16, F-17, F-20, F-22

**Testing criteria:**
- [ ] Publishing a `JobMessage::Render` to `stream:render` gets consumed by the render server
- [ ] After processing, `task:{task_id}` status is `completed` in KeyDB
- [ ] `render:{render_id}:info` has `status=completed`, non-null `s3_key`, `size_bytes`, `duration_ms`
- [ ] Rendered file exists in S3 at the `s3_key` and is a valid MP4 (verify with ffprobe)
- [ ] Output resolution matches project's `output.width` x `output.height`
- [ ] Output duration matches `timeline.total_duration_ms` (within 1 frame tolerance)
- [ ] Output has audio track (if source media had audio)
- [ ] Progress updates show 0.0 → 1.0 progression in `task:{task_id}`
- [ ] Stream message is ACK'd
- [ ] `ProjectEvent::RenderCompleted` is published
- [ ] Setting task status to `cancelling` in KeyDB during render → render stops, task status becomes `failed` with `RENDER_CANCELLED`
- [ ] Partial render with `entries` subset only includes those clips

---

## F-22: Subtitle Rendering Engine

**As a** developer building the render server,
**I want** a subtitle rendering module that rasterizes speech data into GPU-ready textures with word-level animations,
**so that** renders and subtitle previews display animated subtitles.

**Scope:**
- `SubtitleRenderer::new()` — initialize cosmic-text `FontSystem` and `SwashCache`
- `SubtitleRenderer::load_custom_font(data)` — register font in `FontSystem`
- `load_project_fonts(font_system, keydb, s3, project_id)` — download fonts from S3, load into `FontSystem`
- `group_words(words, words_per_group)` → `Vec<SubtitleGroup>`
- `layout_text(text, settings, max_width)` — cosmic-text shaping and layout
- `rasterize_subtitle(renderer, buffer, settings, output_width)` → `SubtitleTexture` (RGBA pixels)
- `draw_background(pixels, color, corner_radius)` — rounded rectangle
- `draw_text(renderer, buffer, pixels, color, offset)` — glyph blitting with alpha blending
- Word animations: `word_opacity_appear`, `word_opacity_fade`, `word_visible_chars_typewriter`, `word_color_karaoke`
- Group animations: `group_opacity`, `group_y_offset`
- `SubtitleTextureCache` — cache rendered textures by (text, animation_state) key
- `compute_subtitle_position(settings, texture, output_w, output_h)` — centered horizontally, at `position_y`
- `render_subtitle_for_frame(cache, renderer, groups, settings, current_ms, output_w, output_h)` → `Option<SubtitleFrame>`

**Depends on:** F-01, F-03 (S3 font download)

**Testing criteria:**
- [ ] `group_words` with 5 words and `words_per_group=2` produces 3 groups (2, 2, 1)
- [ ] `group_words` sets correct `start_ms` (first word) and `end_ms` (last word) per group
- [ ] `rasterize_subtitle` produces non-empty RGBA pixels with correct dimensions
- [ ] Background has correct color and rounded corners (visual inspection or pixel sampling at corners)
- [ ] Text glyphs are rendered at correct positions (text is visible in output texture)
- [ ] `word_opacity_appear`: returns 0.0 before word start, 1.0 after
- [ ] `word_opacity_fade`: returns 0.0 before start, ramps 0→1 over 150ms
- [ ] `word_visible_chars_typewriter`: returns 0 chars before start, all chars at word end
- [ ] `word_color_karaoke`: active word gets full color, others get dimmed color
- [ ] `group_opacity` with FadeIn: opacity goes 0→1 over `in_duration_ms`
- [ ] `group_y_offset` with SlideUp: y offset moves from below to base position
- [ ] `SubtitleTextureCache` returns same texture for same animation state (no re-rasterization)
- [ ] `render_subtitle_for_frame` returns `None` between groups (gaps in speech)
- [ ] `render_subtitle_for_frame` returns `None` when `enabled=false`
- [ ] Custom font loading from S3: font is usable in text layout

---

## F-23: Render Server — Frame Preview

**As a** user,
**I want** to preview a single composited frame at any timeline position,
**so that** I can visually inspect my zoom, transitions, and subtitle settings without doing a full render.

**Scope:**
- `GET /api/v1/projects/:project_id/preview/frame?time_ms=` — on render server (port 3002)
- Reads project meta, timeline, analysis from KeyDB
- Downloads media from S3 (via cache)
- `Timeline::resolve_time(time_ms)` → `(entry_index, entry, time_in_entry)`
- Full GPU pipeline for single frame: decode → NV12→RGBA → zoom → transition → subtitle → PNG encode
- Returns PNG with headers: `X-Timeline-Time-Ms`, `X-Entry-Media-Id`, `X-Entry-Time-Ms`

**Depends on:** F-16, F-17, F-20, F-22

**Testing criteria:**
- [ ] `GET .../preview/frame?time_ms=0` returns 200 with `image/png` content type
- [ ] Response PNG has dimensions matching project output settings
- [ ] `X-Timeline-Time-Ms` header matches requested `time_ms`
- [ ] `X-Entry-Media-Id` header contains the correct media ULID for the given time
- [ ] Requesting `time_ms` beyond `total_duration_ms` returns 404 `TIME_OUT_OF_RANGE`
- [ ] Requesting preview on project with empty timeline returns 404
- [ ] Preview at a transition boundary shows blended frame (not just one source)
- [ ] Preview with zoom keyframes shows zoomed/cropped frame
- [ ] Preview with eye tracking shows the frame centered on eyes

---

## F-24: Render Server — Subtitle Preview

**As a** user,
**I want** to preview the subtitle texture at any timeline position,
**so that** I can inspect subtitle appearance, word animation, and timing without a full render.

**Scope:**
- `GET /api/v1/projects/:project_id/preview/subtitle?time_ms=` — on render server
- Reads project meta, timeline, speech data from KeyDB
- Downloads fonts from S3 if custom
- CPU-only rasterization (no GPU needed)
- Returns RGBA PNG of just the subtitle texture (transparent background)
- Returns 204 No Content if no subtitle is active at the given time
- Headers: `X-Subtitle-Text`, `X-Subtitle-Position-X/Y`, `X-Subtitle-Group-Start-Ms/End-Ms`

**Depends on:** F-22, F-20 (speech data in KeyDB)

**Testing criteria:**
- [ ] `GET .../preview/subtitle?time_ms=X` during active speech returns 200 with `image/png`
- [ ] PNG has transparent background (alpha channel)
- [ ] `X-Subtitle-Text` header contains the currently visible text
- [ ] During gap between speech groups → returns 204 No Content
- [ ] With `subtitles.enabled=false` → returns 204 No Content
- [ ] `time_ms` beyond timeline returns 404 `TIME_OUT_OF_RANGE`
- [ ] Without speech analysis → returns 404 `SPEECH_ANALYSIS_REQUIRED`
- [ ] With custom font uploaded → subtitle uses the custom font (visual check or text dimensions differ from system font)
- [ ] With `word_animation: "karaoke"` → the active word has different color from others in the returned PNG

---

## F-25: Render Server — Media Cache

**As a** render server instance,
**I want** an LRU cache for downloaded S3 media files,
**so that** repeated operations on the same media (analysis → render, or re-render) don't re-download from S3.

**Scope:**
- `MediaCache::new(cache_dir, max_size_bytes)` — create cache directory
- `get_or_download(s3, s3_key, media_id)` → `PathBuf` — returns cached path or downloads from S3
- `invalidate(s3_key)` — remove entry and delete local file
- Eviction: when total cached bytes exceeds `max_size_bytes`, evict LRU entries
- Startup: clean stale temp files from previous runs
- Cache directory: `{TEMP_DIR}/media-cache/`

**Depends on:** F-03

**Testing criteria:**
- [ ] First `get_or_download` for a key downloads from S3 and returns a valid local path
- [ ] Second `get_or_download` for the same key returns immediately without S3 call (verify via request count or timing)
- [ ] Downloaded file matches S3 content (compare SHA-256)
- [ ] After `invalidate`, the local file is deleted and next `get_or_download` re-downloads
- [ ] With `max_size_bytes=100`, caching a 60-byte file then a 60-byte file evicts the first one
- [ ] On startup with stale files in cache dir, files are cleaned up

---

## F-26: Render Server — Health Check

**As an** operator,
**I want** the render server's `/health` endpoint to report GPU availability, model load status, KeyDB/S3 connectivity, and active job count,
**so that** I can monitor the render server fleet.

**Scope:**
- `GET /health` on render server (port 3002)
- Reports: `service`, `status`, `keydb` (connected/disconnected), `s3` (connected/disconnected), `gpu` (available/unavailable), `models_loaded` (true/false), `active_jobs` (count)

**Depends on:** F-20 (render server scaffolding)

**Testing criteria:**
- [ ] With all dependencies available: returns `{"status":"healthy","keydb":"connected","s3":"connected","gpu":"available","models_loaded":true,"active_jobs":0}`
- [ ] `active_jobs` increments to 1 during job processing, returns to 0 after
- [ ] If KeyDB is unreachable: `keydb` reports `"disconnected"` (service may still return 200 for the health check itself)

---

## F-27: Zoom Keyframe Interpolation

**As a** developer building the render pipeline,
**I want** correct zoom keyframe interpolation with easing functions and eye tracking resolution,
**so that** zoom animations are smooth and follow the subject's eyes.

**Scope:**
- `resolve_zoom_center(target, eye_data, source_w, source_h)` — returns `(f32, f32)` normalized coordinates
- `interpolate_zoom(kf_a, kf_b, t, center_a, center_b)` — returns `(cx, cy, zoom_factor)` with easing
- `apply_easing(easing_type, t)` — maps `t` through easing function
- `ZoomParams::crop_rect()` — compute source crop from zoom factor + center, clamped to bounds
- All `EasingType` variants map to correct `keyframe` crate functions
- Eye fallback: when no eye data for a frame, interpolate from last known position; if no data at all, center (0.5, 0.5)

**Depends on:** F-01

**Testing criteria:**
- [ ] `resolve_zoom_center(ZoomTarget::Eyes, Some(eye at 960,540), 1920, 1080)` returns `(0.5, 0.5)`
- [ ] `resolve_zoom_center(ZoomTarget::Eyes, None, ...)` returns `(0.5, 0.5)`
- [ ] `resolve_zoom_center(ZoomTarget::Point{x:0.3,y:0.7}, ...)` returns `(0.3, 0.7)`
- [ ] `interpolate_zoom` with `t=0.0` returns kf_a's values, `t=1.0` returns kf_b's values
- [ ] `interpolate_zoom` with `EaseInOut` and `t=0.5` returns a value between the two keyframes (but not exactly linear midpoint)
- [ ] `apply_easing(Linear, 0.5)` returns 0.5
- [ ] `apply_easing(Step, 0.49)` returns 0.0, `apply_easing(Step, 0.51)` returns 1.0
- [ ] `ZoomParams::crop_rect()` with `zoom_factor=2.0` on 1920x1080 source returns crop of ~960x540
- [ ] `crop_rect` with center at edge (0.0, 0.0) clamps crop to within source bounds

---

## F-28: Transition Detection and Processing

**As a** developer building the render pipeline,
**I want** correct detection of transition regions and frame compositing for all transition types,
**so that** dissolves, fades, slides, and wipes render correctly.

**Scope:**
- `is_in_transition(timeline, entry_index, time_in_entry_ms)` → `Option<TransitionState>`
- `TransitionState`: `transition_type`, `progress` (0.0→1.0), `next_entry_index`, `time_in_next_ms`
- Detection: transition_out region is `[entry.duration - transition.duration, entry.duration)`
- All `TransitionType` variants handled by corresponding GPU shaders (from F-16)

**Depends on:** F-01, F-16

**Testing criteria:**
- [ ] Entry with 10s duration and 500ms transition_out: at 9600ms, `is_in_transition` returns `Some` with `progress=0.2`
- [ ] At 9000ms (before transition region): returns `None`
- [ ] At 9500ms: progress = 0.0
- [ ] At 10000ms: progress = 1.0
- [ ] `next_entry_index` is `entry_index + 1`
- [ ] `time_in_next_ms` equals `time_in_entry - transition_start`
- [ ] Entry without transitions: always returns `None`
- [ ] Last entry with transition_out but no next entry: returns `None` (edge case)

---

## F-29: Audio Mixing for Render

**As a** user rendering a video,
**I want** the audio from all timeline entries to be mixed correctly with crossfades at transitions,
**so that** the rendered video has smooth, continuous audio.

**Scope:**
- `mix_audio(timeline, media_paths, sample_rate)` → `Vec<f32>` PCM
- For each entry: extract trimmed audio from local file
- Resample all segments to common format (48kHz stereo)
- Apply crossfade at transition points (matching transition duration)
- Encode to AAC and mux with video into MP4

**Depends on:** F-17

**Testing criteria:**
- [ ] Single entry: output audio duration matches `trim_end_ms - trim_start_ms`
- [ ] Two entries without transition: audio is concatenated, total duration = sum of durations
- [ ] Two entries with 500ms dissolve transition: audio crossfades smoothly over 500ms
- [ ] Entry with no audio track: silence is inserted for that segment's duration
- [ ] Resampled audio sounds correct (no speed change, no artifacts)
- [ ] AAC encoding produces valid audio stream in the MP4 container

---

## F-30: End-to-End Integration

**As a** user,
**I want** the complete workflow — create project, upload media, analyze, configure timeline, render, download — to work correctly across all three services,
**so that** I can produce a finished video from raw clips.

**Scope:** No new code — this feature verifies all services work together.

**Depends on:** F-04 through F-29

**Testing criteria:**
- [ ] Create project → upload 2 media files → analyze both → configure trim and zoom keyframes → add transition between clips → configure subtitles → render → download: produces a valid MP4 with correct duration, resolution, audio
- [ ] Rendered video shows zoom following eyes (if eye data available)
- [ ] Rendered video shows transition between clips
- [ ] Rendered video has subtitles with correct timing
- [ ] Task polling shows progression from pending → running → completed for both analysis and render
- [ ] Delete project → all KeyDB keys are removed, all S3 objects are removed
- [ ] Two concurrent projects don't interfere with each other
- [ ] Starting a render while another is in progress for the same project returns 409
- [ ] Uploading a font, then rendering with that font in subtitle settings produces subtitles using the custom font
- [ ] Partial render (subset of entries) produces video containing only the specified clips
- [ ] Cancelling a render during progress stops the render and marks task as failed

---

## Feature Dependency Graph

```
F-01 (types)
 ├── F-02 (KeyDB client)
 ├── F-03 (S3 client)
 ├── F-16 (GPU)
 ├── F-17 (FFmpeg)
 ├── F-22 (Subtitles)
 ├── F-27 (Zoom interpolation)
 └── F-28 (Transitions)

F-02 + F-03
 ├── F-04 (API: Projects)
 └── F-05 (Upload: Media upload)

F-04
 ├── F-08 (API: Subtitles)
 ├── F-09 (Upload: Font upload)
 └── F-11 (API: Tasks + Analysis trigger)

F-05
 └── F-14 (Upload: Chunked upload)

F-04 + F-05
 └── F-06 (API: Media CRUD)

F-06
 └── F-07 (API: Timeline CRUD)

F-09
 └── F-10 (API: Font CRUD)

F-07 + F-11
 └── F-12 (API: Render trigger)

F-11
 └── F-13 (API: Analysis results)

F-12 + F-03
 └── F-15 (Upload: Render download)

F-17 + F-01
 ├── F-18 (Analysis: Eye detection)
 └── F-19 (Analysis: Speech-to-text)

F-02 + F-03 + F-16 + F-17 + F-18 + F-19
 └── F-20 (Render: Analysis consumer)

F-03
 └── F-25 (Render: Media cache)

F-20
 ├── F-26 (Render: Health check)
 └── F-24 (Render: Subtitle preview)

F-16 + F-17 + F-20 + F-22
 ├── F-21 (Render: Full render)
 └── F-23 (Render: Frame preview)

F-17
 └── F-29 (Audio mixing)

All features
 └── F-30 (End-to-end integration)
```

---

## Feature Count by Service

| Component | Features | IDs |
|-----------|----------|-----|
| types crate | 1 | F-01 |
| storage crate | 2 | F-02, F-03 |
| ffmpeg crate | 1 | F-17 |
| analysis crate | 2 | F-18, F-19 |
| gpu crate | 1 | F-16 |
| API Server | 7 | F-04, F-06, F-07, F-08, F-11, F-12, F-13 |
| Upload Server | 4 | F-05, F-09, F-14, F-15 |
| Render Server | 7 | F-20, F-21, F-22, F-23, F-24, F-25, F-26 |
| Cross-cutting | 3 | F-27, F-28, F-29 |
| Integration | 1 | F-30 |
| **Total** | **30** | |
