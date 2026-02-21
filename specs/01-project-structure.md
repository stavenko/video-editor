# 01 — Project Structure

> Foundation spec. Referenced by all other specs.

## Cargo Workspace

```
video-editor/
├── Cargo.toml          # workspace root
├── crates/
│   ├── types/          # shared types, IDs, error enums, message schemas
│   ├── storage/        # KeyDB + S3 client abstractions
│   ├── analysis/       # eye detection (SCRFD), STT (whisper-rs)
│   ├── ffmpeg/         # decode/encode via rsmpeg, NVDEC/NVENC
│   ├── gpu/            # wgpu shaders: zoom, transitions, subtitles
│   ├── api-server/     # Service 1: project/timeline CRUD, task management
│   ├── upload-server/  # Service 2: media/font upload, render download
│   └── render-server/  # Service 3: GPU worker (analysis + rendering + preview)
├── models/             # ONNX + GGML model files (git-ignored)
├── specs/              # this folder
└── shaders/            # WGSL shader source files
```

### Workspace `Cargo.toml`

```toml
[workspace]
resolver = "2"
members = ["crates/*"]

[workspace.package]
version = "0.1.0"
edition = "2024"
rust-version = "1.85"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
thiserror = "2"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
tokio = { version = "1", features = ["full"] }
ulid = { version = "1", features = ["serde"] }
axum = { version = "0.8", features = ["multipart"] }
tower-http = { version = "0.6", features = ["cors", "trace"] }
ort = { version = "2", features = ["cuda"] }
whisper-rs = "0.12"
rsmpeg = "0.15"
wgpu = "24"
keyframe = "1"
cosmic-text = "0.12"
swash = "0.1"
font-kit = "0.14"
redis = { version = "0.27", features = ["tokio-comp", "streams"] }
aws-sdk-s3 = "1"
aws-config = "1"
```

### Crate Dependency Graph

```
types     (no internal deps)
  ↑
storage   (depends on: types)
  ↑
analysis  (depends on: types, ffmpeg)
ffmpeg    (depends on: types)
gpu       (depends on: types)
  ↑
api-server      (depends on: types, storage)
upload-server   (depends on: types, storage, ffmpeg)
render-server   (depends on: types, storage, analysis, ffmpeg, gpu)
```

Key constraint: `api-server` has **no** dependency on `analysis`, `ffmpeg`, or `gpu`. It communicates with the render server exclusively through KeyDB.

---

## Service Binaries

### API Server (`api-server`)

- **Port**: 3000
- **Purpose**: Project/timeline/subtitle CRUD, analysis/render trigger (publishes to KeyDB streams), task polling, media listing/info
- **Dependencies**: `types`, `storage`
- **Deployment**: runs anywhere, no GPU required

### Upload/Download Server (`upload-server`)

- **Port**: 3001
- **Purpose**: media upload (multipart to S3), font upload (to S3), render download (from S3), media probing via ffprobe
- **Dependencies**: `types`, `storage`, `ffmpeg` (for ffprobe only)
- **Deployment**: runs anywhere, no GPU required

### Render Server (`render-server`)

- **Port**: 3002
- **Purpose**: GPU worker consuming `stream:analysis` and `stream:render`. Runs SCRFD + Whisper for analysis, full GPU render pipeline for renders. Serves preview endpoints (frame + subtitle)
- **Dependencies**: `types`, `storage`, `analysis`, `ffmpeg`, `gpu`
- **Deployment**: requires NVIDIA GPU with CUDA

---

## Deployment Topology

| Service | GPU Required | Horizontally Scalable | Notes |
|---------|-------------|----------------------|-------|
| API Server | No | Yes | Stateless, reads/writes KeyDB |
| Upload Server | No | Yes | Stateless, reads/writes S3 + KeyDB |
| Render Server | Yes (NVIDIA) | Yes (via consumer groups) | One job at a time per instance |

Multiple render server instances form a consumer group. Each instance claims one job at a time from `stream:analysis` or `stream:render`.

---

## Rust Types

### ProjectMeta

```rust
// crates/types/src/project.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ProjectMeta {
    pub id: Ulid,
    pub name: String,
    pub created_at: String,
    pub updated_at: String,
    pub output: OutputSettings,
    pub subtitles: SubtitleSettings,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OutputSettings {
    pub width: u32,
    pub height: u32,
    pub fps: u32,
}

impl Default for OutputSettings {
    fn default() -> Self {
        Self { width: 1080, height: 1920, fps: 30 }
    }
}
```

`SubtitleSettings` is defined in [spec 04](./04-timeline-model.md#subtitlesettings).

### MediaInfo

```rust
// crates/types/src/media.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MediaInfo {
    pub id: Ulid,
    pub project_id: Ulid,
    pub filename: String,
    pub duration_ms: u64,
    pub width: u32,
    pub height: u32,
    pub fps: f64,
    pub has_audio: bool,
    pub size_bytes: u64,
    pub s3_key: String,
}
```

### RenderInfo

```rust
// crates/types/src/render.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RenderInfo {
    pub render_id: Ulid,
    pub project_id: Ulid,
    pub task_id: Ulid,
    pub status: String,
    pub quality: String,
    pub created_at: String,
    pub completed_at: Option<String>,
    pub size_bytes: Option<u64>,
    pub duration_ms: Option<u64>,
    pub s3_key: Option<String>,
}
```

---

## ID Generation

All entities use ULID (Universally Unique Lexicographically Sortable Identifier).

```rust
use ulid::Ulid;

pub fn new_id() -> Ulid {
    Ulid::new()
}
```

Properties:
- Monotonically sortable by creation time
- 128-bit, encoded as 26-char Crockford Base32
- No coordination needed (no DB sequences)
- Used for: project IDs, media IDs, render IDs, task IDs

---

## Build Dependencies

System packages required on the build/run host:

| Dependency | Min Version | Purpose | Required By |
|-----------|-------------|---------|-------------|
| FFmpeg | 7.0 | Video decode/encode (linked by rsmpeg) | upload-server, render-server |
| CUDA Toolkit | 12.x | GPU compute, NVDEC, NVENC | render-server only |
| ONNX Runtime | 1.17 | SCRFD eye detection inference | render-server only |
| whisper.cpp | — | Speech-to-text (built by whisper-rs) | render-server only |
| Vulkan SDK | 1.3 | wgpu backend | render-server only |
| pkg-config | — | Locating system libraries | all |

The API server binary requires only Rust standard toolchain + KeyDB client. No GPU or media libraries.

The upload server requires FFmpeg for probing media files (ffprobe).

### Model Files

Stored in `models/` (git-ignored, downloaded on first run or via setup script). Only needed on render-server hosts.

| File | Size | Source |
|------|------|--------|
| `scrfd_2.5g_bnkps.onnx` | ~3 MB | InsightFace SCRFD |
| `ggml-large-v3.bin` | ~3 GB | OpenAI Whisper (GGML) |

---

## Cross-References

- Inter-service protocol (KeyDB, S3, streams) → [spec 09](./09-inter-service-protocol.md)
- Timeline schema details → [spec 04](./04-timeline-model.md)
- Analysis pipeline → [spec 03](./03-analysis-pipeline.md)
- REST API endpoint ownership → [spec 02](./02-rest-api.md)
- Error types and per-service state → [spec 08](./08-error-handling-and-concurrency.md)
