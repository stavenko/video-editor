# 08 — Error Handling and Concurrency

> Cross-cutting concerns: error types, HTTP mapping, per-service state, KeyDB-based task management, graceful shutdown, server configuration. Referenced by all other specs.

## Error Types

### Core Error Enum

```rust
// crates/types/src/error.rs

use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    // === Project ===
    #[error("Project {0} not found")]
    ProjectNotFound(Ulid),

    #[error("Project name is required")]
    ProjectNameRequired,

    // === Media ===
    #[error("Media {media_id} not found in project {project_id}")]
    MediaNotFound { project_id: Ulid, media_id: Ulid },

    #[error("Unsupported media format: {0}")]
    UnsupportedFormat(String),

    #[error("Media file is empty or corrupt")]
    CorruptMedia,

    #[error("Media order mismatch: provided IDs don't match existing media")]
    MediaOrderMismatch,

    // === Analysis ===
    #[error("Analysis model not available: {0}")]
    ModelNotAvailable(String),

    #[error("Analysis already running for media {0}")]
    AnalysisAlreadyRunning(Ulid),

    #[error("Speech analysis not available: media has no audio track")]
    NoAudioTrack,

    #[error("Unsupported codec: {0}")]
    UnsupportedCodec(String),

    // === Timeline ===
    #[error("Timeline validation failed: {0}")]
    TimelineValidation(String),

    #[error("Invalid zoom keyframe: {0}")]
    InvalidZoomKeyframe(String),

    #[error("Invalid transition: {0}")]
    InvalidTransition(String),

    // === Render ===
    #[error("Render {render_id} not found in project {project_id}")]
    RenderNotFound { project_id: Ulid, render_id: Ulid },

    #[error("Render already in progress for project {0}")]
    RenderAlreadyInProgress(Ulid),

    #[error("Render cancelled")]
    RenderCancelled,

    #[error("Timeline is empty, nothing to render")]
    EmptyTimeline,

    #[error("Time {requested_ms}ms is out of range (timeline duration: {total_ms}ms)")]
    TimeOutOfRange { requested_ms: u64, total_ms: u64 },

    #[error("Speech analysis required but not available for media {0}")]
    SpeechAnalysisRequired(Ulid),

    // === Font ===
    #[error("Invalid font file: {0}")]
    InvalidFont(String),

    #[error("Font {0} not found")]
    FontNotFound(String),

    // === Task ===
    #[error("Task {0} not found")]
    TaskNotFound(Ulid),

    // === GPU ===
    #[error("GPU not available: {0}")]
    GpuNotAvailable(String),

    #[error("CUDA out of memory")]
    CudaOutOfMemory,

    #[error("Shader compilation failed: {0}")]
    ShaderError(String),

    // === Storage ===
    #[error("KeyDB error: {0}")]
    KeyDb(String),

    #[error("S3 error: {0}")]
    S3(String),

    #[error("S3 upload failed: {0}")]
    S3UploadFailed(String),

    #[error("Service unavailable: {0}")]
    ServiceUnavailable(String),

    #[error("Job timeout: task {0} exceeded maximum duration")]
    JobTimeout(Ulid),

    #[error("Job already claimed by another worker")]
    JobAlreadyClaimed,

    // === I/O ===
    #[error("File I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("JSON serialization error: {0}")]
    Json(#[from] serde_json::Error),

    // === Internal ===
    #[error("Internal error: {0}")]
    Internal(String),
}
```

### HTTP Status Mapping

Each service binary implements `IntoResponse` for `AppError`. The mapping is shared:

```rust
// crates/types/src/error.rs (shared mapping function)

impl AppError {
    pub fn status_and_code(&self) -> (u16, &'static str) {
        match self {
            // 400 Bad Request
            AppError::ProjectNameRequired => (400, "PROJECT_NAME_REQUIRED"),
            AppError::UnsupportedFormat(_) => (400, "UNSUPPORTED_FORMAT"),
            AppError::CorruptMedia => (400, "CORRUPT_MEDIA"),
            AppError::InvalidFont(_) => (400, "INVALID_FONT"),
            AppError::UnsupportedCodec(_) => (400, "UNSUPPORTED_CODEC"),

            // 404 Not Found
            AppError::ProjectNotFound(_) => (404, "PROJECT_NOT_FOUND"),
            AppError::MediaNotFound { .. } => (404, "MEDIA_NOT_FOUND"),
            AppError::RenderNotFound { .. } => (404, "RENDER_NOT_FOUND"),
            AppError::TaskNotFound(_) => (404, "TASK_NOT_FOUND"),
            AppError::FontNotFound(_) => (404, "FONT_NOT_FOUND"),
            AppError::TimeOutOfRange { .. } => (404, "TIME_OUT_OF_RANGE"),
            AppError::SpeechAnalysisRequired(_) => (404, "SPEECH_ANALYSIS_REQUIRED"),

            // 409 Conflict
            AppError::RenderAlreadyInProgress(_) => (409, "RENDER_ALREADY_IN_PROGRESS"),
            AppError::AnalysisAlreadyRunning(_) => (409, "ANALYSIS_ALREADY_RUNNING"),
            AppError::JobAlreadyClaimed => (409, "JOB_ALREADY_CLAIMED"),

            // 422 Unprocessable Entity
            AppError::TimelineValidation(_) => (422, "TIMELINE_VALIDATION"),
            AppError::InvalidZoomKeyframe(_) => (422, "INVALID_ZOOM_KEYFRAME"),
            AppError::InvalidTransition(_) => (422, "INVALID_TRANSITION"),
            AppError::MediaOrderMismatch => (422, "MEDIA_ORDER_MISMATCH"),
            AppError::EmptyTimeline => (422, "EMPTY_TIMELINE"),
            AppError::NoAudioTrack => (422, "NO_AUDIO_TRACK"),

            // 503 Service Unavailable
            AppError::ModelNotAvailable(_) => (503, "MODEL_NOT_AVAILABLE"),
            AppError::GpuNotAvailable(_) => (503, "GPU_NOT_AVAILABLE"),
            AppError::ServiceUnavailable(_) => (503, "SERVICE_UNAVAILABLE"),
            AppError::KeyDb(_) => (503, "KEYDB_UNAVAILABLE"),
            AppError::S3(_) => (503, "S3_UNAVAILABLE"),
            AppError::S3UploadFailed(_) => (503, "S3_UPLOAD_FAILED"),

            // 500 Internal Server Error
            _ => (500, "INTERNAL_ERROR"),
        }
    }
}
```

Each service implements the Axum `IntoResponse` conversion:

```rust
// In each service crate (api-server, upload-server, render-server)

use axum::http::StatusCode;
use axum::response::{IntoResponse, Response};
use axum::Json;

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, code) = self.status_and_code();

        let body = serde_json::json!({
            "error": {
                "code": code,
                "message": self.to_string(),
            }
        });

        (StatusCode::from_u16(status).unwrap(), Json(body)).into_response()
    }
}
```

### Error Codes

Complete list of error codes used in API responses:

| Code | HTTP | Description |
|------|------|-------------|
| `PROJECT_NOT_FOUND` | 404 | Project ID does not exist |
| `PROJECT_NAME_REQUIRED` | 400 | Project name is empty or missing |
| `MEDIA_NOT_FOUND` | 404 | Media ID not in project |
| `UNSUPPORTED_FORMAT` | 400 | File is not a supported video format |
| `CORRUPT_MEDIA` | 400 | File cannot be decoded |
| `MEDIA_ORDER_MISMATCH` | 422 | Reorder list doesn't match existing media |
| `MODEL_NOT_AVAILABLE` | 503 | ONNX/Whisper model file missing |
| `ANALYSIS_ALREADY_RUNNING` | 409 | Analysis task exists for this media |
| `NO_AUDIO_TRACK` | 422 | Speech analysis requested but media has no audio |
| `UNSUPPORTED_CODEC` | 400 | Video/audio codec not supported |
| `TIMELINE_VALIDATION` | 422 | Timeline structure is invalid |
| `INVALID_ZOOM_KEYFRAME` | 422 | Keyframe values out of range |
| `INVALID_TRANSITION` | 422 | Transition configuration invalid |
| `RENDER_NOT_FOUND` | 404 | Render ID not in project |
| `RENDER_ALREADY_IN_PROGRESS` | 409 | Project already has an active render |
| `RENDER_CANCELLED` | — | Internal only (not returned via API) |
| `EMPTY_TIMELINE` | 422 | Nothing to render |
| `TIME_OUT_OF_RANGE` | 404 | Requested time exceeds timeline duration |
| `SPEECH_ANALYSIS_REQUIRED` | 404 | Subtitle preview requires speech analysis |
| `INVALID_FONT` | 400 | Font file cannot be parsed |
| `FONT_NOT_FOUND` | 404 | Font filename not in project |
| `TASK_NOT_FOUND` | 404 | Task ID does not exist |
| `GPU_NOT_AVAILABLE` | 503 | No GPU adapter found |
| `CUDA_OUT_OF_MEMORY` | 500 | GPU memory exhausted |
| `KEYDB_UNAVAILABLE` | 503 | Cannot connect to KeyDB |
| `S3_UNAVAILABLE` | 503 | Cannot connect to S3 |
| `S3_UPLOAD_FAILED` | 503 | S3 upload operation failed |
| `SERVICE_UNAVAILABLE` | 503 | Dependent service is unreachable |
| `JOB_ALREADY_CLAIMED` | 409 | Another worker claimed this job |
| `JOB_TIMEOUT` | 500 | Job exceeded maximum duration |
| `INTERNAL_ERROR` | 500 | Catch-all for unexpected errors |

---

## Per-Service Application State

Each service has its own state struct. No shared in-process state between services.

### API Server State

```rust
// crates/api-server/src/state.rs

pub struct ApiServerState {
    /// KeyDB client for all data operations
    pub keydb: KeyDbClient,

    /// Server configuration
    pub config: ApiServerConfig,
}
```

The API server is stateless beyond its KeyDB connection. No in-process locks — all coordination happens through KeyDB.

### Upload Server State

```rust
// crates/upload-server/src/state.rs

pub struct UploadServerState {
    /// KeyDB client
    pub keydb: KeyDbClient,

    /// S3 client for blob storage
    pub s3: S3Client,

    /// Server configuration
    pub config: UploadServerConfig,
}
```

### Render Server State

```rust
// crates/render-server/src/state.rs

pub struct RenderServerState {
    /// KeyDB client
    pub keydb: KeyDbClient,

    /// S3 client for blob storage
    pub s3: S3Client,

    /// Analysis models (SCRFD + Whisper), loaded at startup
    pub models: Arc<AnalysisModels>,

    /// Shared GPU device + pipelines
    pub gpu: Arc<GpuContext>,

    /// LRU media file cache (S3 downloads cached locally)
    pub media_cache: Arc<MediaCache>,

    /// Server configuration
    pub config: RenderServerConfig,

    /// Consumer ID for stream group membership
    pub consumer_id: String,
}
```

---

## Task Management (KeyDB-Based)

Tasks are stored entirely in KeyDB, surviving service restarts. No in-process `DashMap`.

### Task Lifecycle

```
API Server creates task in KeyDB (status: pending)
    │
    ├── Publishes job to stream:analysis or stream:render
    │
    ▼
Render Server claims job via XREADGROUP
    │
    ├── Updates task status to "running" in KeyDB
    ├── Publishes progress to events:task:{task_id}
    │
    ├── On success: updates status to "completed", sets 24h TTL
    ├── On failure: updates status to "failed", sets 24h TTL
    └── XACK the stream message
```

### Task State in KeyDB

```rust
// crates/types/src/task.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TaskState {
    pub task_id: Ulid,
    pub project_id: Ulid,
    pub task_type: TaskType,
    pub status: TaskStatus,
    pub progress: Option<f64>,
    pub created_at: String,
    pub updated_at: String,
    pub result: Option<serde_json::Value>,
    pub error: Option<TaskError>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum TaskType {
    Analysis { media_ids: Vec<Ulid>, types: Vec<String> },
    Render { render_id: Ulid, quality: String },
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum TaskStatus {
    Pending,
    Running,
    Completed,
    Failed,
    Cancelling,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TaskError {
    pub code: String,
    pub message: String,
}
```

### Task Creation (API Server)

```rust
pub async fn create_task(
    keydb: &mut KeyDbClient,
    project_id: Ulid,
    task_type: TaskType,
) -> Result<Ulid, AppError> {
    let task_id = Ulid::new();

    let task = TaskState {
        task_id,
        project_id,
        task_type,
        status: TaskStatus::Pending,
        progress: None,
        created_at: now_rfc3339(),
        updated_at: now_rfc3339(),
        result: None,
        error: None,
    };

    keydb.set_task(&task).await?;
    keydb.add_task_to_project(project_id, task_id).await?;

    task_id
}
```

### Cancellation

The API server sets `task:{task_id}` status to `"cancelling"` in KeyDB. The render server checks this status periodically (every ~30 frames during rendering, between media files during analysis):

```rust
async fn check_cancellation(keydb: &mut KeyDbClient, task_id: Ulid) -> Result<bool, AppError> {
    let task = keydb.get_task(task_id).await?;
    match task {
        Some(t) => Ok(matches!(t.status, TaskStatus::Cancelling)),
        None => Ok(true), // task deleted, treat as cancelled
    }
}
```

### TTL-Based Cleanup

When a task reaches `completed` or `failed`, the API server (or render server) sets a 24-hour TTL on the `task:{task_id}` key. KeyDB automatically removes expired keys.

```rust
pub async fn finalize_task(
    keydb: &mut KeyDbClient,
    task_id: Ulid,
    status: TaskStatus,
    result: Option<serde_json::Value>,
    error: Option<TaskError>,
) -> Result<(), AppError> {
    let mut task = keydb.get_task(task_id).await?
        .ok_or(AppError::TaskNotFound(task_id))?;

    task.status = status;
    task.progress = if matches!(status, TaskStatus::Completed) { Some(1.0) } else { task.progress };
    task.result = result;
    task.error = error;
    task.updated_at = now_rfc3339();

    keydb.set_task_with_ttl(&task, 24 * 3600).await?;
    Ok(())
}
```

---

## Locking and Atomic Operations

No in-process `RwLock` or `DashMap`. All coordination happens through KeyDB.

### Optimistic Locking with WATCH/MULTI/EXEC

For operations that require read-modify-write (e.g. appending to media_order):

```rust
pub async fn append_media_to_order(
    keydb: &mut KeyDbClient,
    project_id: Ulid,
    media_id: Ulid,
) -> Result<(), AppError> {
    let key = format!("project:{project_id}:media_order");
    keydb.atomic_update(&key, |current| {
        let mut order: Vec<Ulid> = match current {
            Some(json) => serde_json::from_str(&json)?,
            None => Vec::new(),
        };
        order.push(media_id);
        let new_json = serde_json::to_string(&order)?;
        Ok((new_json, ()))
    }).await
}
```

### Render Concurrency Check

"One render per project" is enforced by the API server checking KeyDB before publishing to the stream:

```rust
pub async fn check_no_active_render(
    keydb: &mut KeyDbClient,
    project_id: Ulid,
) -> Result<(), AppError> {
    let task_ids = keydb.list_project_tasks(project_id).await?;
    let has_active = task_ids.iter().any(|task| {
        matches!(task.task_type, TaskType::Render { .. })
            && matches!(task.status, TaskStatus::Pending | TaskStatus::Running)
    });

    if has_active {
        Err(AppError::RenderAlreadyInProgress(project_id))
    } else {
        Ok(())
    }
}
```

---

## Resource Cleanup

### Project Deletion (API Server)

When a project is deleted:

1. Set all active tasks for the project to `"cancelling"` in KeyDB
2. Delete all KeyDB keys with `project:{project_id}:*` prefix
3. Delete all `media:{media_id}:*` keys for project media
4. Delete all `render:{render_id}:*` keys for project renders
5. Delete all `task:{task_id}` keys for project tasks
6. Delete all S3 objects under `projects/{project_id}/`

```rust
pub async fn delete_project_cleanup(
    keydb: &mut KeyDbClient,
    s3: &S3Client,
    project_id: Ulid,
) -> Result<(), AppError> {
    // 1. Cancel active tasks
    let tasks = keydb.list_project_tasks(project_id).await?;
    for task in &tasks {
        if matches!(task.status, TaskStatus::Pending | TaskStatus::Running) {
            let mut t = task.clone();
            t.status = TaskStatus::Cancelling;
            keydb.set_task(&t).await?;
        }
    }

    // 2. Get all media and render IDs for cleanup
    let media_ids = keydb.get_media_order(project_id).await?;
    let render_ids = keydb.list_render_ids(project_id).await?;

    // 3. Delete KeyDB keys
    for media_id in &media_ids {
        keydb.delete_media_info(*media_id).await?;
    }
    for render_id in &render_ids {
        keydb.delete_render_info(*render_id).await?;
    }
    keydb.delete_project(project_id).await?;
    keydb.remove_project_id(project_id).await?;

    // 4. Delete S3 objects
    let prefix = format!("projects/{project_id}/");
    s3.delete_prefix(&prefix).await?;

    Ok(())
}
```

Note: the API server does not have an S3 client directly. It publishes a deletion command or delegates to the upload server. Alternatively, it can use a shared `S3Client` from the `storage` crate for deletions only.

---

## Graceful Shutdown

### API Server

```rust
pub async fn run_api_server(state: Arc<ApiServerState>) -> Result<(), Box<dyn std::error::Error>> {
    let app = build_api_router(state.clone());
    let listener = tokio::net::TcpListener::bind(&state.config.bind_address).await?;
    tracing::info!("API Server listening on {}", state.config.bind_address);

    axum::serve(listener, app)
        .with_graceful_shutdown(shutdown_signal())
        .await?;

    Ok(())
}
```

### Upload Server

```rust
pub async fn run_upload_server(state: Arc<UploadServerState>) -> Result<(), Box<dyn std::error::Error>> {
    let app = build_upload_router(state.clone());
    let listener = tokio::net::TcpListener::bind(&state.config.bind_address).await?;
    tracing::info!("Upload Server listening on {}", state.config.bind_address);

    axum::serve(listener, app)
        .with_graceful_shutdown(shutdown_signal())
        .await?;

    Ok(())
}
```

### Render Server

The render server has additional shutdown logic — it must stop consuming from streams and wait for the current job to complete:

```rust
pub async fn run_render_server(state: Arc<RenderServerState>) -> Result<(), Box<dyn std::error::Error>> {
    let shutdown = CancellationToken::new();

    // Start HTTP server (preview endpoints + health check)
    let app = build_render_router(state.clone());
    let listener = tokio::net::TcpListener::bind(&state.config.bind_address).await?;

    let http_handle = tokio::spawn({
        let shutdown = shutdown.clone();
        async move {
            axum::serve(listener, app)
                .with_graceful_shutdown(shutdown.cancelled_owned())
                .await
        }
    });

    // Start stream consumers
    let analysis_consumer = tokio::spawn({
        let state = state.clone();
        let shutdown = shutdown.clone();
        async move { analysis_consumer_loop(state, shutdown).await }
    });

    let render_consumer = tokio::spawn({
        let state = state.clone();
        let shutdown = shutdown.clone();
        async move { render_consumer_loop(state, shutdown).await }
    });

    // Wait for shutdown signal
    shutdown_signal().await;
    tracing::info!("Render Server shutting down...");
    shutdown.cancel();

    // Wait for consumers to finish current jobs
    let _ = analysis_consumer.await;
    let _ = render_consumer.await;
    let _ = http_handle.await;

    // Clean up temp files
    cleanup_temp_dir(&state.config.temp_dir);
    tracing::info!("Render Server shutdown complete");

    Ok(())
}
```

### Shared Shutdown Signal

```rust
async fn shutdown_signal() {
    let ctrl_c = tokio::signal::ctrl_c();
    let mut sigterm = tokio::signal::unix::signal(
        tokio::signal::unix::SignalKind::terminate()
    ).expect("failed to register SIGTERM handler");

    tokio::select! {
        _ = ctrl_c => { tracing::info!("Received CTRL+C"); }
        _ = sigterm.recv() => { tracing::info!("Received SIGTERM"); }
    }
}
```

---

## Server Configuration

### API Server

| Variable | Default | Description |
|----------|---------|-------------|
| `KEYDB_URL` | — | KeyDB connection URL (required) |
| `API_BIND` | `0.0.0.0:3000` | Server bind address |
| `LOG_LEVEL` | `info` | Tracing filter |
| `LOG_FORMAT` | `pretty` | Log format (`pretty`, `json`) |

```rust
// crates/api-server/src/config.rs

#[derive(Debug, Clone)]
pub struct ApiServerConfig {
    pub keydb_url: String,
    pub bind_address: String,
    pub log_level: String,
    pub log_format: LogFormat,
}

impl ApiServerConfig {
    pub fn from_env() -> Self {
        Self {
            keydb_url: std::env::var("KEYDB_URL").expect("KEYDB_URL is required"),
            bind_address: env_or("API_BIND", "0.0.0.0:3000"),
            log_level: env_or("LOG_LEVEL", "info"),
            log_format: match env_or("LOG_FORMAT", "pretty").as_str() {
                "json" => LogFormat::Json,
                _ => LogFormat::Pretty,
            },
        }
    }
}
```

### Upload Server

| Variable | Default | Description |
|----------|---------|-------------|
| `KEYDB_URL` | — | KeyDB connection URL (required) |
| `S3_ENDPOINT` | — | S3 endpoint (required) |
| `S3_BUCKET` | — | S3 bucket name (required) |
| `S3_ACCESS_KEY` | — | S3 access key (required) |
| `S3_SECRET_KEY` | — | S3 secret key (required) |
| `S3_REGION` | — | S3 region (required) |
| `UPLOAD_BIND` | `0.0.0.0:3001` | Server bind address |
| `UPLOAD_MAX_FILE_SIZE` | `5368709120` | Max upload size in bytes (5 GB) |
| `LOG_LEVEL` | `info` | Tracing filter |
| `LOG_FORMAT` | `pretty` | Log format |

```rust
// crates/upload-server/src/config.rs

#[derive(Debug, Clone)]
pub struct UploadServerConfig {
    pub keydb_url: String,
    pub s3_endpoint: String,
    pub s3_bucket: String,
    pub s3_access_key: String,
    pub s3_secret_key: String,
    pub s3_region: String,
    pub bind_address: String,
    pub max_file_size: u64,
    pub log_level: String,
    pub log_format: LogFormat,
}
```

### Render Server

| Variable | Default | Description |
|----------|---------|-------------|
| `KEYDB_URL` | — | KeyDB connection URL (required) |
| `S3_ENDPOINT` | — | S3 endpoint (required) |
| `S3_BUCKET` | — | S3 bucket name (required) |
| `S3_ACCESS_KEY` | — | S3 access key (required) |
| `S3_SECRET_KEY` | — | S3 secret key (required) |
| `S3_REGION` | — | S3 region (required) |
| `RENDER_BIND` | `0.0.0.0:3002` | Server bind address |
| `MODELS_DIR` | `./models` | ML model files directory |
| `TEMP_DIR` | system temp | Temp directory for media downloads |
| `MEDIA_CACHE_SIZE_MB` | `2048` | LRU media cache size in MB |
| `LOG_LEVEL` | `info` | Tracing filter |
| `LOG_FORMAT` | `pretty` | Log format |

```rust
// crates/render-server/src/config.rs

#[derive(Debug, Clone)]
pub struct RenderServerConfig {
    pub keydb_url: String,
    pub s3_endpoint: String,
    pub s3_bucket: String,
    pub s3_access_key: String,
    pub s3_secret_key: String,
    pub s3_region: String,
    pub bind_address: String,
    pub models_dir: PathBuf,
    pub temp_dir: PathBuf,
    pub media_cache_size_mb: u64,
    pub log_level: String,
    pub log_format: LogFormat,
}
```

### Shared Log Format

```rust
#[derive(Debug, Clone)]
pub enum LogFormat {
    Pretty,
    Json,
}

pub fn init_logging(level: &str, format: &LogFormat) {
    let filter = tracing_subscriber::EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| tracing_subscriber::EnvFilter::new(level));

    match format {
        LogFormat::Pretty => {
            tracing_subscriber::fmt()
                .with_env_filter(filter)
                .with_target(true)
                .init();
        }
        LogFormat::Json => {
            tracing_subscriber::fmt()
                .with_env_filter(filter)
                .json()
                .init();
        }
    }
}

fn env_or(key: &str, default: &str) -> String {
    std::env::var(key).unwrap_or_else(|_| default.to_string())
}
```

---

## Cross-References

- Error variants used throughout all specs
- Per-service state used by each service binary
- KeyDB data model and streams → [spec 09](./09-inter-service-protocol.md)
- API error responses → [spec 02](./02-rest-api.md#error-format)
- Task polling API → [spec 02](./02-rest-api.md#tasks-async-operations)
- Analysis consumer → [spec 03](./03-analysis-pipeline.md)
- Render consumer → [spec 05](./05-render-pipeline.md)
