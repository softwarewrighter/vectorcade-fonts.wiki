# Getting Started

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
vectorcade-fonts = "0.1.0"
vectorcade-shared = "0.1.0"
```

For local development with sibling repos, use path patches in `.cargo/config.toml`:

```toml
[patch.crates-io]
vectorcade-shared = { path = "../vectorcade-shared/vectorcade-shared" }
vectorcade-fonts = { path = "../vectorcade-fonts/vectorcade-fonts" }
```

## Basic Usage

### Direct Font Access

```rust
use vectorcade_fonts::AtariMini;
use vectorcade_shared::font::VectorFont;

fn main() {
    let font = AtariMini;

    // Check if a character is supported
    if font.has_glyph('A') {
        // Get the glyph paths for rendering
        let paths = font.glyph_paths('A');

        for path in paths {
            for cmd in path.cmds {
                // Process MoveTo, LineTo, Close commands
            }
        }
    }

    // Get character advance width
    let advance = font.advance('A');
}
```

### Using FontRegistry

```rust
use vectorcade_fonts::{AtariMini, Cinematronics, Midway, VectorScanline, FontRegistry};
use vectorcade_shared::font::FontStyleId;

fn main() {
    // Create and populate registry
    let mut registry = FontRegistry::new();
    registry.register(AtariMini);
    registry.register(Cinematronics);
    registry.register(Midway);
    registry.register(VectorScanline);

    // Look up font by style ID
    if let Some(font) = registry.get(FontStyleId::ATARI) {
        let paths = font.glyph_paths('S');
        // Render paths...
    }
}
```

## Running the Example

```bash
cargo run --example show_fonts
```

Output:
```
VectorCade Fonts Demo

Style FontStyleId(1):
  Digits:  10/10
  Letters: 26/26
  Punct:   5/5
  Advance: 1

Style FontStyleId(2):
  Digits:  10/10
  Letters: 26/26
  Punct:   5/5
  Advance: 0.85

...
```

## Coordinate System

All glyphs are defined in normalized coordinates:

```mermaid
graph TB
    subgraph Glyph Cell
        direction TB
        TL["(0,1)"] --- TR["(1,1)"]
        TL --- BL["(0,0)"]
        TR --- BR["(1,0)"]
        BL --- BR
    end
```

- **Origin**: Bottom-left `(0, 0)`
- **Width**: `0.0` to `1.0`
- **Height**: `0.0` to `1.0`
- **Advance**: Spacing to next character (varies by font)

## Next Steps

- [[Font Styles]] - Learn about each font's aesthetic
- [[API Reference]] - Complete API documentation
- [[Integration]] - Connect with vectorcade-games
