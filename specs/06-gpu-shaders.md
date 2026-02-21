# 06 — GPU Shaders

> wgpu compute shaders for the render pipeline. Referenced by [spec 05](./05-render-pipeline.md).

## wgpu Setup

### Device Selection

```rust
pub async fn create_gpu_device() -> Result<(wgpu::Device, wgpu::Queue), GpuError> {
    let instance = wgpu::Instance::new(&wgpu::InstanceDescriptor {
        backends: wgpu::Backends::VULKAN,
        ..Default::default()
    });

    let adapter = instance
        .request_adapter(&wgpu::RequestAdapterOptions {
            power_preference: wgpu::PowerPreference::HighPerformance,
            force_fallback_adapter: false,
            compatible_surface: None,
        })
        .await
        .ok_or(GpuError::NoAdapter)?;

    let (device, queue) = adapter
        .request_device(&wgpu::DeviceDescriptor {
            required_features: wgpu::Features::empty(),
            required_limits: wgpu::Limits::default(),
            ..Default::default()
        }, None)
        .await?;

    Ok((device, queue))
}
```

### Shader Module Loading

All shaders are WGSL files in `shaders/` directory, compiled at startup:

```rust
pub struct ShaderPipelines {
    pub nv12_to_rgba: wgpu::ComputePipeline,
    pub rgba_to_nv12: wgpu::ComputePipeline,
    pub zoom: wgpu::ComputePipeline,
    pub dissolve: wgpu::ComputePipeline,
    pub fade_black: wgpu::ComputePipeline,
    pub slide: wgpu::ComputePipeline,
    pub wipe: wgpu::ComputePipeline,
    pub subtitle_composite: wgpu::ComputePipeline,
}
```

---

## Zoom Shader

**File**: `shaders/zoom.wgsl`

Samples a crop region from the source and writes to the output at target resolution. Uses bilinear interpolation for sub-pixel accuracy.

### Bindings

```wgsl
@group(0) @binding(0) var source: texture_2d<f32>;       // RGBA source
@group(0) @binding(1) var output: texture_storage_2d<rgba8unorm, write>; // RGBA output
@group(0) @binding(2) var bilinear_sampler: sampler;

struct ZoomParams {
    crop_left: f32,     // source crop origin X (pixels)
    crop_top: f32,      // source crop origin Y (pixels)
    crop_width: f32,    // source crop size W (pixels)
    crop_height: f32,   // source crop size H (pixels)
    output_width: f32,
    output_height: f32,
    source_width: f32,
    source_height: f32,
}

@group(0) @binding(3) var<uniform> params: ZoomParams;
```

### Compute Kernel

```wgsl
@compute @workgroup_size(16, 16)
fn zoom_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let out_x = gid.x;
    let out_y = gid.y;

    if out_x >= u32(params.output_width) || out_y >= u32(params.output_height) {
        return;
    }

    // Map output pixel to source coordinates within crop region
    let u = f32(out_x) / params.output_width;
    let v = f32(out_y) / params.output_height;

    let src_x = (params.crop_left + u * params.crop_width) / params.source_width;
    let src_y = (params.crop_top + v * params.crop_height) / params.source_height;

    let color = textureSampleLevel(source, bilinear_sampler, vec2<f32>(src_x, src_y), 0.0);

    textureStore(output, vec2<i32>(i32(out_x), i32(out_y)), color);
}
```

**Dispatch**: `ceil(output_width / 16) x ceil(output_height / 16) x 1`

---

## Transition Shaders

All transitions take two input frames (A and B) and a progress value `t` (0.0 → 1.0).

### Common Bindings

```wgsl
@group(0) @binding(0) var frame_a: texture_2d<f32>;
@group(0) @binding(1) var frame_b: texture_2d<f32>;
@group(0) @binding(2) var output: texture_storage_2d<rgba8unorm, write>;
@group(0) @binding(3) var tex_sampler: sampler;

struct TransitionParams {
    t: f32,             // progress 0.0–1.0
    width: f32,
    height: f32,
    direction: u32,     // 0=left, 1=right, 2=up, 3=down (for slide/wipe)
}

@group(0) @binding(4) var<uniform> params: TransitionParams;
```

### Dissolve

**File**: `shaders/dissolve.wgsl`

```wgsl
@compute @workgroup_size(16, 16)
fn dissolve_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= u32(params.width) || y >= u32(params.height) { return; }

    let uv = vec2<f32>(f32(x) / params.width, f32(y) / params.height);
    let a = textureSampleLevel(frame_a, tex_sampler, uv, 0.0);
    let b = textureSampleLevel(frame_b, tex_sampler, uv, 0.0);

    let result = mix(a, b, params.t);
    textureStore(output, vec2<i32>(i32(x), i32(y)), result);
}
```

### Fade to/from Black

**File**: `shaders/fade_black.wgsl`

```wgsl
@compute @workgroup_size(16, 16)
fn fade_black_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= u32(params.width) || y >= u32(params.height) { return; }

    let uv = vec2<f32>(f32(x) / params.width, f32(y) / params.height);

    // direction 0 = fade to black (frame_a → black)
    // direction 1 = fade from black (black → frame_b)
    var result: vec4<f32>;
    if params.direction == 0u {
        let a = textureSampleLevel(frame_a, tex_sampler, uv, 0.0);
        result = a * (1.0 - params.t);
    } else {
        let b = textureSampleLevel(frame_b, tex_sampler, uv, 0.0);
        result = b * params.t;
    }
    result.a = 1.0;  // keep alpha fully opaque

    textureStore(output, vec2<i32>(i32(x), i32(y)), result);
}
```

### Slide

**File**: `shaders/slide.wgsl`

New frame slides over the old frame.

```wgsl
@compute @workgroup_size(16, 16)
fn slide_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= u32(params.width) || y >= u32(params.height) { return; }

    let uv = vec2<f32>(f32(x) / params.width, f32(y) / params.height);
    var offset: vec2<f32>;

    // Compute slide offset based on direction
    switch params.direction {
        case 0u: { offset = vec2<f32>(1.0 - params.t, 0.0); }  // left
        case 1u: { offset = vec2<f32>(params.t - 1.0, 0.0); }  // right
        case 2u: { offset = vec2<f32>(0.0, 1.0 - params.t); }  // up
        default: { offset = vec2<f32>(0.0, params.t - 1.0); }   // down
    }

    let uv_b = uv + offset;

    var result: vec4<f32>;
    if uv_b.x >= 0.0 && uv_b.x <= 1.0 && uv_b.y >= 0.0 && uv_b.y <= 1.0 {
        result = textureSampleLevel(frame_b, tex_sampler, uv_b, 0.0);
    } else {
        result = textureSampleLevel(frame_a, tex_sampler, uv, 0.0);
    }

    textureStore(output, vec2<i32>(i32(x), i32(y)), result);
}
```

### Wipe

**File**: `shaders/wipe.wgsl`

Hard-edge linear wipe.

```wgsl
@compute @workgroup_size(16, 16)
fn wipe_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= u32(params.width) || y >= u32(params.height) { return; }

    let uv = vec2<f32>(f32(x) / params.width, f32(y) / params.height);

    var edge: f32;
    switch params.direction {
        case 0u: { edge = 1.0 - uv.x; }  // wipe left
        case 1u: { edge = uv.x; }         // wipe right
        case 2u: { edge = 1.0 - uv.y; }   // wipe up
        default: { edge = uv.y; }          // wipe down
    }

    let a = textureSampleLevel(frame_a, tex_sampler, uv, 0.0);
    let b = textureSampleLevel(frame_b, tex_sampler, uv, 0.0);

    // Soft edge (2px anti-alias)
    let edge_width = 2.0 / params.width;
    let blend = smoothstep(params.t - edge_width, params.t + edge_width, edge);

    let result = mix(b, a, blend);
    textureStore(output, vec2<i32>(i32(x), i32(y)), result);
}
```

---

## Subtitle Composite Shader

**File**: `shaders/subtitle_composite.wgsl`

Alpha-blends a subtitle texture over the frame.

```wgsl
@group(0) @binding(0) var frame: texture_2d<f32>;
@group(0) @binding(1) var subtitle: texture_2d<f32>;       // RGBA with alpha
@group(0) @binding(2) var output: texture_storage_2d<rgba8unorm, write>;
@group(0) @binding(3) var tex_sampler: sampler;

struct CompositeParams {
    frame_width: f32,
    frame_height: f32,
    subtitle_x: f32,       // top-left X position on frame
    subtitle_y: f32,       // top-left Y position on frame
    subtitle_width: f32,
    subtitle_height: f32,
    opacity: f32,          // global subtitle opacity (0.0–1.0)
    _padding: f32,
}

@group(0) @binding(4) var<uniform> params: CompositeParams;

@compute @workgroup_size(16, 16)
fn composite_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= u32(params.frame_width) || y >= u32(params.frame_height) { return; }

    let frame_uv = vec2<f32>(f32(x) / params.frame_width, f32(y) / params.frame_height);
    var color = textureSampleLevel(frame, tex_sampler, frame_uv, 0.0);

    // Check if this pixel is within subtitle region
    let sx = f32(x) - params.subtitle_x;
    let sy = f32(y) - params.subtitle_y;

    if sx >= 0.0 && sx < params.subtitle_width && sy >= 0.0 && sy < params.subtitle_height {
        let sub_uv = vec2<f32>(sx / params.subtitle_width, sy / params.subtitle_height);
        let sub = textureSampleLevel(subtitle, tex_sampler, sub_uv, 0.0);

        let alpha = sub.a * params.opacity;
        color = vec4<f32>(
            mix(color.rgb, sub.rgb, alpha),
            1.0
        );
    }

    textureStore(output, vec2<i32>(i32(x), i32(y)), color);
}
```

---

## Color Conversion Shaders

### NV12 → RGBA

**File**: `shaders/nv12_to_rgba.wgsl`

NV12 format: Y plane (full resolution) + interleaved UV plane (half resolution).

```wgsl
@group(0) @binding(0) var<storage, read> y_plane: array<u32>;     // Y values packed
@group(0) @binding(1) var<storage, read> uv_plane: array<u32>;    // UV interleaved
@group(0) @binding(2) var output: texture_storage_2d<rgba8unorm, write>;

struct ConvertParams {
    width: u32,
    height: u32,
}

@group(0) @binding(3) var<uniform> params: ConvertParams;

@compute @workgroup_size(16, 16)
fn nv12_to_rgba_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= params.width || y >= params.height { return; }

    let y_idx = y * params.width + x;
    let uv_idx = (y / 2u) * params.width + (x & ~1u);  // UV is half-height, pairs

    let y_val = f32(extractBits(y_plane[y_idx / 4u], (y_idx % 4u) * 8u, 8u)) / 255.0;
    let u_val = f32(extractBits(uv_plane[uv_idx / 4u], (uv_idx % 4u) * 8u, 8u)) / 255.0 - 0.5;
    let v_val = f32(extractBits(uv_plane[(uv_idx + 1u) / 4u], ((uv_idx + 1u) % 4u) * 8u, 8u)) / 255.0 - 0.5;

    // BT.709 YUV to RGB
    let r = clamp(y_val + 1.5748 * v_val, 0.0, 1.0);
    let g = clamp(y_val - 0.1873 * u_val - 0.4681 * v_val, 0.0, 1.0);
    let b = clamp(y_val + 1.8556 * u_val, 0.0, 1.0);

    textureStore(output, vec2<i32>(i32(x), i32(y)), vec4<f32>(r, g, b, 1.0));
}
```

### RGBA → NV12

**File**: `shaders/rgba_to_nv12.wgsl`

Inverse conversion for NVENC input. Produces Y plane at full resolution and UV plane at half resolution. UV is computed only for even-row, even-column pixels.

```wgsl
@group(0) @binding(0) var source: texture_2d<f32>;
@group(0) @binding(1) var<storage, read_write> y_plane: array<u32>;
@group(0) @binding(2) var<storage, read_write> uv_plane: array<u32>;
@group(0) @binding(3) var tex_sampler: sampler;

struct ConvertParams {
    width: u32,
    height: u32,
}

@group(0) @binding(4) var<uniform> params: ConvertParams;

@compute @workgroup_size(16, 16)
fn rgba_to_nv12_main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let x = gid.x;
    let y = gid.y;
    if x >= params.width || y >= params.height { return; }

    let uv = vec2<f32>(f32(x) / f32(params.width), f32(y) / f32(params.height));
    let rgb = textureSampleLevel(source, tex_sampler, uv, 0.0).rgb;

    // BT.709 RGB to YUV
    let y_val = 0.2126 * rgb.r + 0.7152 * rgb.g + 0.0722 * rgb.b;
    let u_val = -0.1146 * rgb.r - 0.3854 * rgb.g + 0.5 * rgb.b + 0.5;
    let v_val = 0.5 * rgb.r - 0.4542 * rgb.g - 0.0458 * rgb.b + 0.5;

    // Write Y
    let y_byte = u32(clamp(y_val * 255.0, 0.0, 255.0));
    let y_idx = y * params.width + x;
    // atomicStore or direct store depending on packing strategy

    // Write UV (only for even pixels)
    if (x % 2u == 0u) && (y % 2u == 0u) {
        let u_byte = u32(clamp(u_val * 255.0, 0.0, 255.0));
        let v_byte = u32(clamp(v_val * 255.0, 0.0, 255.0));
        let uv_idx = (y / 2u) * params.width + x;
        // Store U at uv_idx, V at uv_idx+1
    }
}
```

> **Note**: The exact byte packing depends on how rsmpeg/NVENC expects the NV12 layout. Implementation must match the CUDA surface layout.

---

## Buffer Management

### Texture Sizes

All textures are pre-allocated once per render:

```rust
pub struct GpuBuffers {
    // Source frame
    pub source_rgba: wgpu::Texture,       // src_w x src_h, Rgba8Unorm

    // Output frames
    pub output_rgba: wgpu::Texture,       // out_w x out_h, Rgba8Unorm
    pub transition_rgba: wgpu::Texture,   // out_w x out_h, Rgba8Unorm (second clip)

    // Subtitle overlay
    pub subtitle_rgba: wgpu::Texture,     // out_w x subtitle_h, Rgba8Unorm

    // NV12 buffers (storage buffers, not textures)
    pub nv12_y_in: wgpu::Buffer,          // src_w * src_h bytes
    pub nv12_uv_in: wgpu::Buffer,         // src_w * src_h / 2 bytes
    pub nv12_y_out: wgpu::Buffer,         // out_w * out_h bytes
    pub nv12_uv_out: wgpu::Buffer,        // out_w * out_h / 2 bytes

    // Uniform buffers
    pub zoom_params: wgpu::Buffer,
    pub transition_params: wgpu::Buffer,
    pub composite_params: wgpu::Buffer,
    pub convert_params: wgpu::Buffer,
}
```

### Per-Frame Update

Only uniform buffers are written per frame (crop params, transition progress). Texture data is written via `queue.write_texture` or `queue.write_buffer`.

---

## Vulkan-CUDA Interop

NVDEC produces frames as CUDA surfaces. wgpu uses Vulkan. Transferring data between them:

### Strategy: CPU Staging

For v1, use CPU staging (simpler, adequate for real-time at 30fps):

1. NVDEC decodes frame → CUDA surface (GPU)
2. `cuMemcpyDtoH` → CPU buffer (NV12 bytes)
3. `queue.write_buffer` → wgpu storage buffer (GPU, Vulkan)
4. Run compute shaders
5. `buffer.map_async` + read → CPU buffer (NV12 bytes)
6. `cuMemcpyHtoD` → NVENC input surface (GPU)

### Future Optimization: Direct Interop

Vulkan external memory extensions (`VK_KHR_external_memory_fd`) can import CUDA allocations directly into Vulkan. This eliminates the CPU round-trip but requires:

- `wgpu` Vulkan backend with raw handle access
- CUDA driver API for `cuExternalMemoryGetMappedBuffer`
- Matching memory layout between CUDA and Vulkan

This optimization is deferred to a later version.

## Performance Targets

| Operation | Target (1080x1920) |
|-----------|-------------------|
| NV12 → RGBA | < 0.5 ms |
| Zoom + crop | < 0.5 ms |
| Transition blend | < 0.5 ms |
| Subtitle composite | < 0.3 ms |
| RGBA → NV12 | < 0.5 ms |
| **Total GPU per frame** | **< 2.5 ms** |

At 30fps, each frame has ~33ms budget. GPU processing uses < 8% of frame budget, leaving room for decode/encode overhead.

## Cross-References

- Render pipeline integration → [spec 05](./05-render-pipeline.md)
- Zoom parameters from timeline → [spec 04](./04-timeline-model.md#zoomkeyframe)
- Transition types → [spec 04](./04-timeline-model.md#transitiontype)
- Subtitle texture from rasterizer → [spec 07](./07-subtitle-rendering.md)
