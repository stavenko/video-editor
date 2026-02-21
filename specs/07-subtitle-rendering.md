# 07 — Subtitle Rendering

> Rasterizes speech data into GPU-ready textures. Integrated into render pipeline ([spec 05](./05-render-pipeline.md)), composited via GPU shader ([spec 06](./06-gpu-shaders.md#subtitle-composite-shader)).

## Overview

```
Speech data (words + timestamps)
    │
    ▼
Word grouping (N words per group)
    │
    ▼
cosmic-text shaping + layout
    │
    ▼
swash glyph rasterization
    │
    ▼
RGBA texture (text + background + animations)
    │
    ▼
GPU composite shader (blended over video frame)
```

## Word Grouping

Speech words are grouped for display based on `words_per_group` setting:

```rust
pub struct SubtitleGroup {
    pub words: Vec<WordTiming>,
    pub start_ms: u64,      // first word's start_ms
    pub end_ms: u64,         // last word's end_ms
    pub text: String,        // joined words
}

pub fn group_words(words: &[WordTiming], words_per_group: u32) -> Vec<SubtitleGroup> {
    words
        .chunks(words_per_group as usize)
        .map(|chunk| {
            SubtitleGroup {
                words: chunk.to_vec(),
                start_ms: chunk.first().unwrap().start_ms,
                end_ms: chunk.last().unwrap().end_ms,
                text: chunk.iter().map(|w| w.word.as_str()).collect::<Vec<_>>().join(" "),
            }
        })
        .collect()
}
```

## Text Shaping and Layout

Using `cosmic-text` for Unicode-aware text shaping (critical for Russian text with Cyrillic script):

```rust
use cosmic_text::{FontSystem, SwashCache, Buffer, Metrics, Attrs, Family, Weight};

pub struct SubtitleRenderer {
    font_system: FontSystem,
    swash_cache: SwashCache,
}

impl SubtitleRenderer {
    pub fn new() -> Self {
        let font_system = FontSystem::new();
        let swash_cache = SwashCache::new();
        Self { font_system, swash_cache }
    }

    pub fn load_custom_font(&mut self, font_data: Vec<u8>) {
        self.font_system.db_mut().load_font_data(font_data);
    }

    pub fn layout_text(
        &mut self,
        text: &str,
        settings: &SubtitleSettings,
        max_width: f32,
    ) -> Buffer {
        let metrics = Metrics::new(settings.font_size, settings.font_size * 1.2);
        let mut buffer = Buffer::new(&mut self.font_system, metrics);

        let attrs = Attrs::new()
            .family(Family::Name(&settings.font_family))
            .weight(Weight(settings.font_weight));

        buffer.set_text(&mut self.font_system, text, attrs, cosmic_text::Shaping::Advanced);
        buffer.set_size(&mut self.font_system, Some(max_width), None);
        buffer.shape_until_scroll(&mut self.font_system, false);

        buffer
    }
}
```

## Glyph Rasterization

Using `swash` (via cosmic-text's `SwashCache`) to rasterize individual glyphs:

```rust
pub fn rasterize_subtitle(
    renderer: &mut SubtitleRenderer,
    buffer: &Buffer,
    settings: &SubtitleSettings,
    output_width: u32,
) -> SubtitleTexture {
    let layout_width = buffer.size().0.unwrap_or(output_width as f32);
    let layout_height = compute_buffer_height(buffer);

    // Add padding for background
    let [pad_l, pad_t, pad_r, pad_b] = settings.background_padding;
    let tex_width = (layout_width + pad_l + pad_r).ceil() as u32;
    let tex_height = (layout_height + pad_t + pad_b).ceil() as u32;

    let mut pixels = vec![0u8; (tex_width * tex_height * 4) as usize]; // RGBA

    // 1. Draw background rectangle
    draw_background(
        &mut pixels, tex_width, tex_height,
        &settings.background_color,
        settings.background_corner_radius,
    );

    // 2. Draw text stroke (if stroke_width > 0)
    if settings.stroke_width > 0.0 {
        draw_text_with_offset(
            renderer, buffer, &mut pixels,
            tex_width, pad_l, pad_t,
            &settings.stroke_color,
            settings.stroke_width,
        );
    }

    // 3. Draw text fill
    draw_text(
        renderer, buffer, &mut pixels,
        tex_width, pad_l, pad_t,
        &settings.color,
    );

    SubtitleTexture {
        pixels,
        width: tex_width,
        height: tex_height,
    }
}

fn draw_text(
    renderer: &mut SubtitleRenderer,
    buffer: &Buffer,
    pixels: &mut [u8],
    tex_width: u32,
    offset_x: f32,
    offset_y: f32,
    color: &[u8; 4],
) {
    for run in buffer.layout_runs() {
        for glyph in run.glyphs.iter() {
            let physical = glyph.physical((offset_x, offset_y), 1.0);

            if let Some(image) = renderer.swash_cache.get_image(
                &mut renderer.font_system,
                physical.cache_key,
            ) {
                // Blit glyph image onto pixel buffer
                let gx = physical.x + image.placement.left;
                let gy = physical.y as i32 - image.placement.top + run.line_y as i32;

                for row in 0..image.placement.height as i32 {
                    for col in 0..image.placement.width as i32 {
                        let px = gx + col;
                        let py = gy + row;
                        if px < 0 || py < 0 || px >= tex_width as i32 || py >= (pixels.len() / (tex_width as usize * 4)) as i32 {
                            continue;
                        }

                        let src_idx = (row * image.placement.width as i32 + col) as usize;
                        let alpha = image.data[src_idx] as f32 / 255.0;

                        let dst_idx = ((py as u32 * tex_width + px as u32) * 4) as usize;
                        // Alpha-blend glyph onto buffer
                        for c in 0..3 {
                            let dst = pixels[dst_idx + c] as f32 / 255.0;
                            let src = color[c] as f32 / 255.0;
                            pixels[dst_idx + c] = ((src * alpha + dst * (1.0 - alpha)) * 255.0) as u8;
                        }
                        let dst_a = pixels[dst_idx + 3] as f32 / 255.0;
                        pixels[dst_idx + 3] = ((alpha + dst_a * (1.0 - alpha)) * 255.0) as u8;
                    }
                }
            }
        }
    }
}
```

## Background Drawing

Rounded rectangle background behind subtitle text:

```rust
fn draw_background(
    pixels: &mut [u8],
    width: u32,
    height: u32,
    color: &[u8; 4],
    corner_radius: f32,
) {
    for y in 0..height {
        for x in 0..width {
            let inside = is_inside_rounded_rect(
                x as f32, y as f32,
                width as f32, height as f32,
                corner_radius,
            );

            if inside > 0.0 {
                let idx = ((y * width + x) * 4) as usize;
                let alpha = inside * (color[3] as f32 / 255.0);
                pixels[idx] = color[0];
                pixels[idx + 1] = color[1];
                pixels[idx + 2] = color[2];
                pixels[idx + 3] = (alpha * 255.0) as u8;
            }
        }
    }
}

/// Returns 0.0 if outside, 1.0 if inside, 0.0–1.0 for anti-aliased edge.
fn is_inside_rounded_rect(x: f32, y: f32, w: f32, h: f32, r: f32) -> f32 {
    let r = r.min(w / 2.0).min(h / 2.0);

    // Distance to nearest corner center
    let cx = if x < r { r } else if x > w - r { w - r } else { x };
    let cy = if y < r { r } else if y > h - r { h - r } else { y };

    if (x < r || x > w - r) && (y < r || y > h - r) {
        let dx = x - cx;
        let dy = y - cy;
        let dist = (dx * dx + dy * dy).sqrt();
        (r - dist + 0.5).clamp(0.0, 1.0)  // 0.5px anti-alias
    } else {
        1.0
    }
}
```

## Word Animations

Applied per-word within a subtitle group, based on `word_animation` setting.

### Appear

Words become visible instantly at their `start_ms`:

```rust
fn word_opacity_appear(word: &WordTiming, current_ms: u64) -> f32 {
    if current_ms >= word.start_ms { 1.0 } else { 0.0 }
}
```

### Fade

Words fade in over 150ms starting at their `start_ms`:

```rust
fn word_opacity_fade(word: &WordTiming, current_ms: u64) -> f32 {
    if current_ms < word.start_ms {
        0.0
    } else {
        let elapsed = (current_ms - word.start_ms) as f32;
        (elapsed / 150.0).min(1.0)
    }
}
```

### Typewriter

Characters appear one at a time across the word's duration:

```rust
fn word_visible_chars_typewriter(word: &WordTiming, current_ms: u64) -> usize {
    if current_ms < word.start_ms {
        return 0;
    }
    let duration = (word.end_ms - word.start_ms) as f32;
    let elapsed = (current_ms - word.start_ms) as f32;
    let fraction = (elapsed / duration).min(1.0);
    let total_chars = word.word.chars().count();
    (fraction * total_chars as f32).ceil() as usize
}
```

### Karaoke

Current word is fully opaque (color from settings), other words are dimmed:

```rust
fn word_color_karaoke(
    word: &WordTiming,
    current_ms: u64,
    active_color: [u8; 4],
    dim_factor: f32,  // 0.5 = 50% brightness
) -> [u8; 4] {
    let is_active = current_ms >= word.start_ms && current_ms < word.end_ms;
    if is_active {
        active_color
    } else if current_ms >= word.end_ms {
        // Already spoken — dim
        [
            (active_color[0] as f32 * dim_factor) as u8,
            (active_color[1] as f32 * dim_factor) as u8,
            (active_color[2] as f32 * dim_factor) as u8,
            active_color[3],
        ]
    } else {
        // Not yet spoken — dim
        [
            (active_color[0] as f32 * dim_factor) as u8,
            (active_color[1] as f32 * dim_factor) as u8,
            (active_color[2] as f32 * dim_factor) as u8,
            active_color[3],
        ]
    }
}
```

## Group In/Out Animations

Applied to the entire subtitle group texture.

### Fade In/Out

Modify the `opacity` parameter passed to the GPU composite shader:

```rust
fn group_opacity(
    group: &SubtitleGroup,
    current_ms: u64,
    in_anim: SubtitleAnimation,
    out_anim: SubtitleAnimation,
    in_duration_ms: u32,
    out_duration_ms: u32,
) -> f32 {
    let mut opacity = 1.0f32;

    // In animation
    if matches!(in_anim, SubtitleAnimation::FadeIn) {
        let elapsed = current_ms.saturating_sub(group.start_ms) as f32;
        opacity = opacity.min((elapsed / in_duration_ms as f32).min(1.0));
    }

    // Out animation
    if matches!(out_anim, SubtitleAnimation::FadeOut) {
        let remaining = group.end_ms.saturating_sub(current_ms) as f32;
        opacity = opacity.min((remaining / out_duration_ms as f32).min(1.0));
    }

    opacity
}
```

### Slide Up/Down

Modify the `subtitle_y` parameter passed to the GPU composite shader:

```rust
fn group_y_offset(
    group: &SubtitleGroup,
    current_ms: u64,
    base_y: f32,
    in_anim: SubtitleAnimation,
    out_anim: SubtitleAnimation,
    in_duration_ms: u32,
    out_duration_ms: u32,
    slide_distance: f32,  // pixels
) -> f32 {
    let mut y = base_y;

    match in_anim {
        SubtitleAnimation::SlideUp => {
            let t = ((current_ms.saturating_sub(group.start_ms) as f32) / in_duration_ms as f32).min(1.0);
            let eased = ease_out_cubic(t);
            y += slide_distance * (1.0 - eased);
        }
        SubtitleAnimation::SlideDown => {
            let t = ((current_ms.saturating_sub(group.start_ms) as f32) / in_duration_ms as f32).min(1.0);
            let eased = ease_out_cubic(t);
            y -= slide_distance * (1.0 - eased);
        }
        _ => {}
    }

    match out_anim {
        SubtitleAnimation::SlideDown => {
            let remaining = group.end_ms.saturating_sub(current_ms) as f32;
            if remaining < out_duration_ms as f32 {
                let t = 1.0 - remaining / out_duration_ms as f32;
                let eased = ease_in_cubic(t);
                y += slide_distance * eased;
            }
        }
        SubtitleAnimation::SlideUp => {
            let remaining = group.end_ms.saturating_sub(current_ms) as f32;
            if remaining < out_duration_ms as f32 {
                let t = 1.0 - remaining / out_duration_ms as f32;
                let eased = ease_in_cubic(t);
                y -= slide_distance * eased;
            }
        }
        _ => {}
    }

    y
}
```

## Font Management

### System Fonts

`cosmic-text::FontSystem` loads system fonts automatically. Default font stack:

1. User-specified `font_family`
2. `"Inter"` (fallback)
3. System sans-serif

### Custom Font Loading

Fonts are uploaded via the upload server ([spec 02](./02-rest-api.md#font-upload)) and stored in S3. Font metadata is stored in KeyDB. At render time, the render server downloads fonts from S3 via `S3Client` and loads them into the `FontSystem`:

```rust
pub async fn load_project_fonts(
    font_system: &mut FontSystem,
    keydb: &mut KeyDbClient,
    s3: &S3Client,
    project_id: Ulid,
) -> Result<(), SubtitleError> {
    let fonts = keydb.list_fonts(project_id).await?;

    for font_info in &fonts {
        let data = s3.download_bytes(&font_info.s3_key).await?;
        font_system.db_mut().load_font_data(data);
    }

    Ok(())
}
```

### Font Probing

On font upload, the upload server extracts family name and weight using `font-kit`, then stores the metadata in KeyDB:

```rust
use font_kit::font::Font;

pub struct FontInfo {
    pub filename: String,
    pub family: String,
    pub weight: u16,
    pub style: String,  // "normal" | "italic"
}

pub fn probe_font(data: &[u8], filename: &str) -> Result<FontInfo, SubtitleError> {
    let font = Font::from_bytes(data.into(), 0)?;
    let properties = font.properties();

    Ok(FontInfo {
        filename: filename.to_string(),
        family: font.family_name(),
        weight: properties.weight.0 as u16,
        style: if properties.style == font_kit::properties::Style::Italic {
            "italic".to_string()
        } else {
            "normal".to_string()
        },
    })
}
```

## Glyph Caching

Subtitle groups often repeat (same text displayed across multiple frames). Cache at two levels:

### Level 1: Glyph Cache (per-glyph)

Handled by `cosmic-text::SwashCache` internally. Rasterized glyph images are cached by cache key (font + size + glyph ID).

### Level 2: Group Texture Cache (per-subtitle-group)

Cache the fully rendered RGBA texture for each subtitle group:

```rust
use std::collections::HashMap;

pub struct SubtitleTextureCache {
    /// Key: (group_text, animation_state_hash)
    /// Value: rendered RGBA texture
    cache: HashMap<u64, SubtitleTexture>,
}

impl SubtitleTextureCache {
    pub fn get_or_render(
        &mut self,
        group: &SubtitleGroup,
        current_ms: u64,
        settings: &SubtitleSettings,
        renderer: &mut SubtitleRenderer,
        output_width: u32,
    ) -> &SubtitleTexture {
        // For "appear" animation, the cache key includes which words are visible
        // For "karaoke", it includes which word is active
        // For static text (all words visible, no animation), just the group text
        let key = compute_cache_key(group, current_ms, settings);

        self.cache.entry(key).or_insert_with(|| {
            let buffer = renderer.layout_text(
                &group.text,
                settings,
                output_width as f32 * settings.max_width_fraction,
            );
            rasterize_subtitle(renderer, &buffer, settings, output_width)
        })
    }

    /// Clear cache when subtitle settings change or between entries
    pub fn invalidate(&mut self) {
        self.cache.clear();
    }
}
```

## Subtitle Positioning

Vertical position is determined by `position_y` (fraction of output height):

```rust
pub fn compute_subtitle_position(
    settings: &SubtitleSettings,
    texture: &SubtitleTexture,
    output_width: u32,
    output_height: u32,
) -> (f32, f32) {
    let x = (output_width as f32 - texture.width as f32) / 2.0;  // centered horizontally
    let y = output_height as f32 * settings.position_y - texture.height as f32 / 2.0;
    (x.max(0.0), y.clamp(0.0, output_height as f32 - texture.height as f32))
}
```

## Render Integration

Called from the render pipeline ([spec 05](./05-render-pipeline.md)) for each frame:

```rust
pub fn render_subtitle_for_frame(
    cache: &mut SubtitleTextureCache,
    renderer: &mut SubtitleRenderer,
    groups: &[SubtitleGroup],
    settings: &SubtitleSettings,
    current_ms: u64,
    output_width: u32,
    output_height: u32,
) -> Option<SubtitleFrame> {
    if !settings.enabled {
        return None;
    }

    // Find active group
    let group = groups.iter().find(|g| current_ms >= g.start_ms && current_ms < g.end_ms)?;

    // Get or render texture
    let texture = cache.get_or_render(group, current_ms, settings, renderer, output_width);

    // Compute position with animations
    let (base_x, base_y) = compute_subtitle_position(settings, texture, output_width, output_height);
    let opacity = group_opacity(group, current_ms, settings.in_animation, settings.out_animation, settings.in_duration_ms, settings.out_duration_ms);
    let y = group_y_offset(group, current_ms, base_y, settings.in_animation, settings.out_animation, settings.in_duration_ms, settings.out_duration_ms, 30.0);

    Some(SubtitleFrame {
        texture: texture.clone(),
        x: base_x,
        y,
        opacity,
    })
}
```

## Cross-References

- Speech data source → [spec 03](./03-analysis-pipeline.md)
- SubtitleSettings type → [spec 04](./04-timeline-model.md#subtitlesettings)
- GPU composite shader → [spec 06](./06-gpu-shaders.md#subtitle-composite-shader)
- Render pipeline integration → [spec 05](./05-render-pipeline.md#stage-5-subtitle-burn-in)
- Font upload API → [spec 02](./02-rest-api.md#font-upload)
- Font storage (S3 + KeyDB) → [spec 09](./09-inter-service-protocol.md)
