# API Reference

## Public Exports

```rust
pub use atari::AtariMini;
pub use cinematronics::Cinematronics;
pub use midway::Midway;
pub use scanline::VectorScanline;
pub use registry::FontRegistry;
```

---

## Font Structs

### AtariMini

```rust
pub struct AtariMini;
```

Boxy, utilitarian font inspired by classic Atari arcade games.

**Trait Implementation**: `VectorFont`

| Method | Return | Description |
|--------|--------|-------------|
| `style_id()` | `FontStyleId::ATARI` | Style identifier (1) |
| `has_glyph(ch)` | `bool` | Supports 0-9, A-Z, space, `.,:- ` |
| `glyph_paths(ch)` | `Vec<GlyphPath>` | Stroke paths for character |
| `advance(ch)` | `1.0` | Character width |

---

### Cinematronics

```rust
pub struct Cinematronics;
```

Thin, angular font with 45° diagonals.

**Trait Implementation**: `VectorFont`

| Method | Return | Description |
|--------|--------|-------------|
| `style_id()` | `FontStyleId::CINEMATRONICS` | Style identifier (2) |
| `has_glyph(ch)` | `bool` | Supports 0-9, A-Z, space, `.,:- ` |
| `glyph_paths(ch)` | `Vec<GlyphPath>` | Stroke paths for character |
| `advance(ch)` | `0.85` | Narrower character width |

---

### Midway

```rust
pub struct Midway;
```

Rounded font with wider proportions.

**Trait Implementation**: `VectorFont`

| Method | Return | Description |
|--------|--------|-------------|
| `style_id()` | `FontStyleId::MIDWAY` | Style identifier (3) |
| `has_glyph(ch)` | `bool` | Supports 0-9, A-Z, space, `.,:- ` |
| `glyph_paths(ch)` | `Vec<GlyphPath>` | Stroke paths for character |
| `advance(ch)` | `1.1` | Wider character width |

---

### VectorScanline

```rust
pub struct VectorScanline;
```

Distressed font with broken line segments.

**Trait Implementation**: `VectorFont`

| Method | Return | Description |
|--------|--------|-------------|
| `style_id()` | `FontStyleId::VECTOR_SCANLINE` | Style identifier (4) |
| `has_glyph(ch)` | `bool` | Supports 0-9, A-Z, space, `.,:- ` |
| `glyph_paths(ch)` | `Vec<GlyphPath>` | Broken stroke paths |
| `advance(ch)` | `1.0` | Standard character width |

---

## FontRegistry

```rust
pub struct FontRegistry {
    fonts: Vec<Box<dyn VectorFont + Send + Sync>>,
}
```

Central lookup for registered fonts.

### Methods

#### new

```rust
pub fn new() -> Self
```

Creates an empty registry.

#### register

```rust
pub fn register<F: VectorFont + Send + Sync + 'static>(&mut self, f: F)
```

Registers a font implementation.

#### get

```rust
pub fn get(&self, style: FontStyleId) -> Option<&(dyn VectorFont + Send + Sync)>
```

Looks up a font by style ID.

### Example

```rust
let mut reg = FontRegistry::new();
reg.register(AtariMini);
reg.register(Cinematronics);

let font = reg.get(FontStyleId::ATARI).unwrap();
let paths = font.glyph_paths('X');
```

---

## Types from vectorcade-shared

### VectorFont Trait

```rust
pub trait VectorFont {
    fn style_id(&self) -> FontStyleId;
    fn has_glyph(&self, ch: char) -> bool;
    fn glyph_paths(&self, ch: char) -> Vec<GlyphPath>;
    fn advance(&self, ch: char) -> f32;
}
```

### FontStyleId

```rust
pub struct FontStyleId(pub u32);

impl FontStyleId {
    pub const DEFAULT: FontStyleId = FontStyleId(0);
    pub const ATARI: FontStyleId = FontStyleId(1);
    pub const CINEMATRONICS: FontStyleId = FontStyleId(2);
    pub const MIDWAY: FontStyleId = FontStyleId(3);
    pub const VECTOR_SCANLINE: FontStyleId = FontStyleId(4);
}
```

### GlyphPath

```rust
pub struct GlyphPath {
    pub cmds: Vec<GlyphPathCmd>,
}
```

### GlyphPathCmd

```rust
pub enum GlyphPathCmd {
    MoveTo(Vec2),
    LineTo(Vec2),
    Close,
}
```

---

## Rendering a Glyph

```mermaid
sequenceDiagram
    participant App
    participant Font
    participant Renderer

    App->>Font: has_glyph('A')
    Font-->>App: true

    App->>Font: glyph_paths('A')
    Font-->>App: Vec of GlyphPath

    loop Each GlyphPath
        loop Each GlyphPathCmd
            App->>Renderer: process cmd
            alt MoveTo
                Renderer->>Renderer: move pen
            else LineTo
                Renderer->>Renderer: draw line
            else Close
                Renderer->>Renderer: close path
            end
        end
    end
```

## See Also

- [[Getting Started]] - Usage examples
- [[Architecture]] - Implementation details
