# Integration

## VectorCade Ecosystem

vectorcade-fonts integrates with other VectorCade crates:

```mermaid
flowchart LR
    subgraph Game Layer
        GAMES[vectorcade-games]
        PONG[pong]
    end

    subgraph Core Layer
        SHARED[vectorcade-shared]
        FONTS[vectorcade-fonts]
    end

    subgraph Render Layer
        RENDER[vectorcade-render-wgpu]
    end

    subgraph App Layer
        WEB[vectorcade-web-yew]
    end

    PONG --> GAMES
    GAMES --> SHARED
    GAMES --> FONTS
    RENDER --> SHARED
    RENDER --> FONTS
    WEB --> GAMES
    WEB --> RENDER

    style FONTS fill:#f9f,stroke:#333,stroke-width:2px
```

## With vectorcade-games

Games emit `DrawCmd::Text` with a `FontStyleId`. The renderer uses vectorcade-fonts to convert text to stroke paths.

### Game Side

```rust
// In a game's render function
use vectorcade_shared::draw::DrawCmd;
use vectorcade_shared::font::FontStyleId;

fn render(&self, out: &mut Vec<DrawCmd>) {
    out.push(DrawCmd::Text {
        pos: [0.5, 0.9],
        s: format!("SCORE: {}", self.score),
        size_px: 24.0,
        color: Rgba(1.0, 1.0, 1.0, 1.0),
        style: FontStyleId::ATARI,  // Choose font style
    });
}
```

### Renderer Side

```rust
// In renderer's text handling
use vectorcade_fonts::{AtariMini, Cinematronics, Midway, VectorScanline, FontRegistry};
use vectorcade_shared::font::{FontStyleId, VectorFont};

fn setup_fonts() -> FontRegistry {
    let mut reg = FontRegistry::new();
    reg.register(AtariMini);
    reg.register(Cinematronics);
    reg.register(Midway);
    reg.register(VectorScanline);
    reg
}

fn render_text(registry: &FontRegistry, text: &str, style: FontStyleId) {
    let font = registry.get(style).unwrap_or_else(||
        registry.get(FontStyleId::ATARI).unwrap()
    );

    let mut x = 0.0;
    for ch in text.chars() {
        if font.has_glyph(ch) {
            let paths = font.glyph_paths(ch);
            // Render paths at position x...
        }
        x += font.advance(ch);
    }
}
```

## Data Flow

```mermaid
sequenceDiagram
    participant Game
    participant DrawList
    participant Renderer
    participant FontRegistry
    participant Font

    Game->>DrawList: DrawCmd::Text
    DrawList->>Renderer: process commands

    Renderer->>FontRegistry: get(FontStyleId)
    FontRegistry-->>Renderer: font reference

    loop Each character
        Renderer->>Font: has_glyph(ch)
        Font-->>Renderer: true/false

        Renderer->>Font: glyph_paths(ch)
        Font-->>Renderer: Vec of GlyphPath

        Renderer->>Renderer: tessellate paths
        Renderer->>Renderer: draw triangles

        Renderer->>Font: advance(ch)
        Font-->>Renderer: spacing
    end
```

## Local Development Setup

For developing multiple vectorcade crates together:

### Directory Structure

```
arcade/
  vectorcade-shared/
  vectorcade-fonts/      <-- This crate
  vectorcade-games/
  vectorcade-render-wgpu/
  vectorcade-web-yew/
```

### Cargo Patches

Each repo includes `.cargo/config.toml`:

```toml
[patch.crates-io]
vectorcade-shared = { path = "../vectorcade-shared/vectorcade-shared" }
vectorcade-fonts = { path = "../vectorcade-fonts/vectorcade-fonts" }
vectorcade-games = { path = "../vectorcade-games/vectorcade-games" }
vectorcade-render-wgpu = { path = "../vectorcade-render-wgpu/vectorcade-render-wgpu" }
```

## Font Selection by Game

Different games can use different fonts for distinct aesthetics:

```mermaid
graph TD
    subgraph Games
        PONG[Pong]
        AST[Asteroids]
        LANDER[Lunar Lander]
        BATTLE[Battlezone]
    end

    subgraph Fonts
        ATARI[AtariMini]
        CINE[Cinematronics]
        MID[Midway]
        SCAN[VectorScanline]
    end

    PONG --> MID
    AST --> ATARI
    LANDER --> ATARI
    BATTLE --> CINE
```

### Example: Pong with Midway Font

```rust
pub struct PongGame {
    font_style: FontStyleId,
    // ...
}

impl PongGame {
    pub fn new() -> Self {
        Self {
            font_style: FontStyleId::MIDWAY,  // Friendlier look
            // ...
        }
    }
}
```

## Testing Integration

```bash
# Build games with fonts
cd vectorcade-games
cargo check

# Run font example
cd vectorcade-fonts
cargo run --example show_fonts
```

## See Also

- [[Getting Started]] - Basic usage
- [[Architecture]] - Technical design
- [[API Reference]] - Complete API
