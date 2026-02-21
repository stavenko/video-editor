# 04 — Timeline Model

> Data model for the editing timeline. Defines types used by [spec 02](./02-rest-api.md#timeline) API and consumed by [spec 05](./05-render-pipeline.md) render pipeline.

## Timeline Structure

A timeline is an ordered list of entries, one per media file, following `media_order` from KeyDB (`project:{pid}:media_order`). The timeline itself is stored in KeyDB at `project:{pid}:timeline` (see [spec 09](./09-inter-service-protocol.md)).

```rust
// crates/types/src/timeline.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Timeline {
    pub entries: Vec<TimelineEntry>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TimelineEntry {
    pub media_id: Ulid,

    /// Start of trimmed region in source media (milliseconds).
    /// 0 = beginning of file.
    pub trim_start_ms: u64,

    /// End of trimmed region in source media (milliseconds).
    /// Equals source duration by default.
    pub trim_end_ms: u64,

    /// Zoom keyframes, ordered by time_ms (relative to trimmed start).
    /// Empty = no zoom (1.0x, centered).
    pub zoom_keyframes: Vec<ZoomKeyframe>,

    /// Transition applied at the beginning of this entry.
    pub transition_in: Option<Transition>,

    /// Transition applied at the end of this entry.
    pub transition_out: Option<Transition>,

    /// Per-entry subtitle overrides. If None, uses project-level settings.
    pub subtitle_overrides: Option<SubtitleOverrides>,
}
```

### Computed Properties

```rust
impl TimelineEntry {
    /// Effective duration of this entry in the output.
    pub fn duration_ms(&self) -> u64 {
        self.trim_end_ms - self.trim_start_ms
    }
}

impl Timeline {
    /// Total output duration (sum of all entry durations).
    /// Transition durations do NOT reduce total duration — they overlap.
    pub fn total_duration_ms(&self) -> u64 {
        self.entries.iter().map(|e| e.duration_ms()).sum()
    }
}
```

## ZoomKeyframe

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ZoomKeyframe {
    /// Time offset from the entry's trim_start_ms (milliseconds).
    pub time_ms: u64,

    /// Where to center the zoom.
    pub target: ZoomTarget,

    /// Zoom multiplier. 1.0 = no zoom, 2.0 = 2x zoom (crop 50%).
    /// Range: 1.0..=5.0
    pub zoom_factor: f32,

    /// Easing function for interpolation TO this keyframe.
    pub easing: EasingType,
}
```

### ZoomTarget

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(untagged)]
pub enum ZoomTarget {
    /// Track detected eyes. Resolved at render time from analysis data.
    #[serde(rename = "eyes")]
    Eyes,

    /// Fixed point in normalized coordinates (0.0–1.0).
    Point { x: f32, y: f32 },
}
```

JSON representation:
```json
{ "target": "eyes" }
{ "target": { "x": 0.5, "y": 0.3 } }
```

### Zoom Target Resolution

At render time, `ZoomTarget::Eyes` is resolved per-frame:

```rust
pub fn resolve_zoom_center(
    target: &ZoomTarget,
    eye_data: Option<&EyeFrameData>,
    source_width: u32,
    source_height: u32,
) -> (f32, f32) {
    match target {
        ZoomTarget::Eyes => {
            if let Some(eyes) = eye_data.and_then(|d| d.eyes.as_ref()) {
                // Normalize to 0.0–1.0
                (eyes.x / source_width as f32, eyes.y / source_height as f32)
            } else {
                // Fallback: center of frame
                (0.5, 0.5)
            }
        }
        ZoomTarget::Point { x, y } => (*x, *y),
    }
}
```

When target is `Eyes` but no eye data exists for a frame (detection returned `null`), the system interpolates from the last known eye position. If no eye data exists at all, falls back to center (0.5, 0.5).

### Zoom Interpolation

Between keyframes, `zoom_factor` and `target` position are interpolated:

```rust
use keyframe::functions::*;

pub fn interpolate_zoom(
    kf_a: &ZoomKeyframe,
    kf_b: &ZoomKeyframe,
    t: f64,  // 0.0–1.0 between the two keyframes
    center_a: (f32, f32),
    center_b: (f32, f32),
) -> (f32, f32, f32) {
    let eased_t = apply_easing(kf_b.easing, t);
    let zoom = lerp(kf_a.zoom_factor, kf_b.zoom_factor, eased_t as f32);
    let cx = lerp(center_a.0, center_b.0, eased_t as f32);
    let cy = lerp(center_a.1, center_b.1, eased_t as f32);
    (cx, cy, zoom)
}

fn lerp(a: f32, b: f32, t: f32) -> f32 {
    a + (b - a) * t
}
```

## EasingType

Maps to functions from the `keyframe` crate:

```rust
#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum EasingType {
    Linear,
    EaseIn,
    EaseOut,
    EaseInOut,
    EaseInCubic,
    EaseOutCubic,
    EaseInOutCubic,
    Step,
}

pub fn apply_easing(easing: EasingType, t: f64) -> f64 {
    match easing {
        EasingType::Linear => keyframe::functions::linear(t),
        EasingType::EaseIn => keyframe::functions::ease_in(t),
        EasingType::EaseOut => keyframe::functions::ease_out(t),
        EasingType::EaseInOut => keyframe::functions::ease_in_out(t),
        EasingType::EaseInCubic => keyframe::functions::ease_in_cubic(t),
        EasingType::EaseOutCubic => keyframe::functions::ease_out_cubic(t),
        EasingType::EaseInOutCubic => keyframe::functions::ease_in_out_cubic(t),
        EasingType::Step => keyframe::functions::step(t),
    }
}
```

## TransitionType

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Transition {
    #[serde(rename = "type")]
    pub transition_type: TransitionType,
    pub duration_ms: u32,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum TransitionType {
    /// Cross-dissolve between two clips
    Dissolve,
    /// Fade from/to black
    FadeFromBlack,
    FadeToBlack,
    /// Slide new clip over old
    SlideLeft,
    SlideRight,
    SlideUp,
    SlideDown,
    /// Linear wipe
    WipeLeft,
    WipeRight,
    WipeUp,
    WipeDown,
}
```

### Transition Timing

Transitions are rendered as overlapping regions:

```
Entry A:    [==========]
Entry B:         [==========]
Transition:      [====]
                 ↑ duration_ms
```

- `transition_out` of entry A and `transition_in` of entry B are the **same** transition (they must match in type and duration)
- If only one side specifies a transition, the other side implicitly matches
- If both sides specify conflicting transitions, the `transition_in` of the later entry wins

## SubtitleSettings

Project-level defaults (stored in KeyDB as part of `project:{pid}:meta`):

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SubtitleSettings {
    pub enabled: bool,
    pub font_family: String,
    pub font_size: f32,
    pub font_weight: u16,
    pub color: [u8; 4],             // RGBA
    pub stroke_color: [u8; 4],
    pub stroke_width: f32,
    pub background_color: [u8; 4],
    pub background_padding: [f32; 4], // left, top, right, bottom
    pub background_corner_radius: f32,
    pub position_y: f32,             // 0.0–1.0, fraction of output height
    pub max_width_fraction: f32,     // fraction of output width
    pub word_animation: WordAnimation,
    pub words_per_group: u32,
    pub in_animation: SubtitleAnimation,
    pub out_animation: SubtitleAnimation,
    pub in_duration_ms: u32,
    pub out_duration_ms: u32,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum WordAnimation {
    /// Words appear instantly when spoken
    Appear,
    /// Words fade in
    Fade,
    /// Words appear one character at a time
    Typewriter,
    /// Current word highlighted, others dimmed
    Karaoke,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum SubtitleAnimation {
    None,
    FadeIn,
    FadeOut,
    SlideUp,
    SlideDown,
}
```

### SubtitleOverrides

Per-entry overrides (sparse — only specified fields override project defaults):

```rust
#[derive(Debug, Clone, Serialize, Deserialize, Default)]
pub struct SubtitleOverrides {
    #[serde(skip_serializing_if = "Option::is_none")]
    pub enabled: Option<bool>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub font_size: Option<f32>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub position_y: Option<f32>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub word_animation: Option<WordAnimation>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub words_per_group: Option<u32>,
}
```

## Validation Rules

### Timeline

1. Every `media_id` in entries must exist in `media_order`
2. Entry order must match `media_order`
3. No duplicate `media_id` values

### TimelineEntry

1. `trim_start_ms < trim_end_ms`
2. `trim_end_ms <= source_duration_ms`
3. `trim_start_ms >= 0` (implicit, u64)

### ZoomKeyframe

1. `time_ms` values must be strictly ascending within an entry
2. `time_ms` must be `< entry.duration_ms()`
3. `zoom_factor` in range `1.0..=5.0`
4. `Point` target: `x` and `y` in range `0.0..=1.0`

### Transition

1. `duration_ms > 0`
2. `duration_ms` must not exceed the shorter of the two adjacent entries' durations
3. Matching transitions between adjacent entries must agree on `type` and `duration_ms`

### SubtitleSettings

1. `font_size > 0.0`
2. `font_weight` in range `100..=900`, multiples of 100
3. `position_y` in range `0.0..=1.0`
4. `max_width_fraction` in range `0.1..=1.0`
5. `words_per_group >= 1`
6. `stroke_width >= 0.0`

## Default Timeline Entry

Created automatically on media upload:

```rust
impl TimelineEntry {
    pub fn default_for_media(media_id: Ulid, duration_ms: u64) -> Self {
        Self {
            media_id,
            trim_start_ms: 0,
            trim_end_ms: duration_ms,
            zoom_keyframes: vec![],
            transition_in: None,
            transition_out: None,
            subtitle_overrides: None,
        }
    }
}
```

## JSON Serialization Example

Full timeline JSON (stored in KeyDB at `project:{pid}:timeline`):

```json
{
  "entries": [
    {
      "media_id": "01JABCDEF0000000000000001",
      "trim_start_ms": 500,
      "trim_end_ms": 15000,
      "zoom_keyframes": [
        {
          "time_ms": 0,
          "target": "eyes",
          "zoom_factor": 1.0,
          "easing": "linear"
        },
        {
          "time_ms": 2000,
          "target": "eyes",
          "zoom_factor": 2.0,
          "easing": "ease_in_out"
        },
        {
          "time_ms": 10000,
          "target": { "x": 0.5, "y": 0.5 },
          "zoom_factor": 1.0,
          "easing": "ease_out"
        }
      ],
      "transition_in": null,
      "transition_out": {
        "type": "dissolve",
        "duration_ms": 500
      },
      "subtitle_overrides": null
    },
    {
      "media_id": "01JABCDEF0000000000000002",
      "trim_start_ms": 0,
      "trim_end_ms": 30000,
      "zoom_keyframes": [],
      "transition_in": {
        "type": "dissolve",
        "duration_ms": 500
      },
      "transition_out": {
        "type": "fade_to_black",
        "duration_ms": 300
      },
      "subtitle_overrides": {
        "font_size": 48.0,
        "position_y": 0.85
      }
    }
  ]
}
```

## Cross-References

- KeyDB storage schema → [spec 09](./09-inter-service-protocol.md)
- Project structure → [spec 01](./01-project-structure.md)
- API endpoints for editing → [spec 02](./02-rest-api.md#timeline)
- Eye data resolution → [spec 03](./03-analysis-pipeline.md)
- Render consumption → [spec 05](./05-render-pipeline.md)
- GPU zoom shader → [spec 06](./06-gpu-shaders.md#zoom-shader)
- Subtitle rendering → [spec 07](./07-subtitle-rendering.md)
