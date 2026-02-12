# Architecture

## Repository Position in DAG

vectorcade-fonts is part of a multi-repository architecture:

```mermaid
graph TD
    SHARED[vectorcade-shared] --> FONTS[vectorcade-fonts]
    SHARED --> RENDER[vectorcade-render-wgpu]
    SHARED --> GAMES[vectorcade-games]

    FONTS --> GAMES
    FONTS --> RENDER

    GAMES --> WEB[vectorcade-web-yew]
    RENDER --> WEB

    style FONTS fill:#f9f,stroke:#333,stroke-width:4px
```

## Dependencies

```mermaid
graph LR
    subgraph External
        GLAM[glam 0.27]
    end

    subgraph VectorCade
        SHARED[vectorcade-shared]
    end

    FONTS[vectorcade-fonts] --> SHARED
    FONTS --> GLAM
    SHARED --> GLAM
```

**From vectorcade-shared**:
- `VectorFont` trait
- `FontStyleId` enum
- `GlyphPath` and `GlyphPathCmd` types
- `glam::Vec2` (re-exported)

## Module Structure

```mermaid
graph TB
    subgraph vectorcade-fonts crate
        LIB[lib.rs] --> ATARI[atari.rs]
        LIB --> CINE[cinematronics.rs]
        LIB --> MID[midway.rs]
        LIB --> SCAN[scanline.rs]
        LIB --> REG[registry.rs]
    end

    subgraph Public API
        PUB1[AtariMini]
        PUB2[Cinematronics]
        PUB3[Midway]
        PUB4[VectorScanline]
        PUB5[FontRegistry]
    end

    ATARI --> PUB1
    CINE --> PUB2
    MID --> PUB3
    SCAN --> PUB4
    REG --> PUB5
```

## Glyph Data Format

All fonts use a static data-driven approach:

```mermaid
graph LR
    subgraph Glyph Data
        DATA["&[(bool, f32, f32)]"]
    end

    subgraph Commands
        MV[MoveTo]
        LN[LineTo]
    end

    DATA --> |true| MV
    DATA --> |false| LN

    MV --> PATH[GlyphPath]
    LN --> PATH
```

**Data tuple format**: `(is_move, x, y)`
- `is_move = true`: `GlyphPathCmd::MoveTo(Vec2::new(x, y))`
- `is_move = false`: `GlyphPathCmd::LineTo(Vec2::new(x, y))`

## Font Implementation Pattern

Each font module follows this pattern:

```rust
// 1. Struct definition
pub struct FontName;

// 2. VectorFont trait implementation
impl VectorFont for FontName {
    fn style_id(&self) -> FontStyleId;
    fn has_glyph(&self, ch: char) -> bool;
    fn glyph_paths(&self, ch: char) -> Vec<GlyphPath>;
    fn advance(&self, ch: char) -> f32;
}

// 3. Helper function for glyph lookup
fn glyph(ch: char) -> Vec<GlyphPath>;

// 4. Static glyph data arrays
static DIGITS: [&[(bool, f32, f32)]; 10];
static LETTERS: [&[(bool, f32, f32)]; 26];
```

## VectorScanline Special Processing

```mermaid
flowchart TD
    INPUT[Input Line Segment] --> CHECK{Length > 0.15?}
    CHECK -->|No| OUTPUT1[Output unchanged]
    CHECK -->|Yes| LOOP[Break into segments]

    LOOP --> SEG[Draw 0.12 segment]
    SEG --> GAP[Skip 0.04 gap]
    GAP --> MORE{More length?}
    MORE -->|Yes| LOOP
    MORE -->|No| OUTPUT2[Output broken path]
```

## sw-checklist Constraints

The crate adheres to strict code quality rules:

| Rule | Limit | Current |
|------|-------|---------|
| Functions per module | 7 max | 7 each |
| Modules per crate | 7 max | 6 |
| Lines per function | 50 max | All under 25 |
| Lines per file | 350 max | All compliant |

## Source Files

| File | Purpose | Lines |
|------|---------|-------|
| [lib.rs](https://github.com/softwarewrighter/vectorcade-fonts/blob/main/vectorcade-fonts/src/lib.rs) | Public exports | ~15 |
| [registry.rs](https://github.com/softwarewrighter/vectorcade-fonts/blob/main/vectorcade-fonts/src/registry.rs) | FontRegistry | ~20 |
| [atari.rs](https://github.com/softwarewrighter/vectorcade-fonts/blob/main/vectorcade-fonts/src/atari.rs) | AtariMini font | ~90 |
| [cinematronics.rs](https://github.com/softwarewrighter/vectorcade-fonts/blob/main/vectorcade-fonts/src/cinematronics.rs) | Cinematronics font | ~105 |
| [midway.rs](https://github.com/softwarewrighter/vectorcade-fonts/blob/main/vectorcade-fonts/src/midway.rs) | Midway font | ~115 |
| [scanline.rs](https://github.com/softwarewrighter/vectorcade-fonts/blob/main/vectorcade-fonts/src/scanline.rs) | VectorScanline font | ~100 |

## See Also

- [[API Reference]] - Detailed API documentation
- [[Integration]] - How to use with other crates
