# Font Styles

vectorcade-fonts provides four distinct font styles, each evoking a different classic arcade aesthetic.

## AtariMini

**Style ID**: `FontStyleId::ATARI` (1)

**Aesthetic**: Boxy, utilitarian

**Inspired By**: Asteroids, Lunar Lander score displays

**Characteristics**:
- Right angles preferred
- Uniform stroke segments
- Clean, functional appearance
- Standard 1.0 advance width

```mermaid
graph LR
    subgraph AtariMini Letter A
        A1["Start"] --> A2["Up"]
        A2 --> A3["Right"]
        A3 --> A4["Down"]
        A4 -.-> A5["Crossbar"]
    end
```

**Best For**: Classic Atari-style games, scores, high-score tables

---

## Cinematronics

**Style ID**: `FontStyleId::CINEMATRONICS` (2)

**Aesthetic**: Thin, angular with 45° diagonals

**Inspired By**: Star Castle, Armor Attack

**Characteristics**:
- Heavy use of 45° diagonal lines
- Narrower proportions (0.85 advance)
- Taller, more elegant appearance
- Angular corners and transitions

```mermaid
graph LR
    subgraph Cinematronics Letter A
        C1["Diagonal up"] --> C2["Peak"]
        C2 --> C3["Diagonal down"]
        C3 -.-> C4["Thin crossbar"]
    end
```

**Best For**: Space-themed games, sci-fi aesthetics, sleek interfaces

---

## Midway

**Style ID**: `FontStyleId::MIDWAY` (3)

**Aesthetic**: Slightly rounded, wider proportions

**Inspired By**: Omega Race

**Characteristics**:
- Rounded corners (approximated with extra vertices)
- Wider, friendlier proportions (1.1 advance)
- Softer appearance than ATARI
- More elaborate curves

```mermaid
graph LR
    subgraph Midway Letter O
        M1["Rounded corner"] --> M2["Curve top"]
        M2 --> M3["Rounded corner"]
        M3 --> M4["Curve bottom"]
        M4 --> M1
    end
```

**Best For**: Action games, racing games, friendlier aesthetics

---

## VectorScanline

**Style ID**: `FontStyleId::VECTOR_SCANLINE` (4)

**Aesthetic**: Broken segments simulating worn CRT phosphor

**Inspired By**: Aged arcade monitors, beam jitter effect

**Characteristics**:
- Based on ATARI glyph shapes
- Line segments broken into pieces with gaps
- Simulates phosphor decay or beam instability
- Creates nostalgic "worn" appearance

```mermaid
graph LR
    subgraph VectorScanline Effect
        S1["Segment"] -.-> S2["Gap"]
        S2 -.-> S3["Segment"]
        S3 -.-> S4["Gap"]
        S4 -.-> S5["Segment"]
    end
```

**Effect Parameters**:
- Segment length: ~0.12 units
- Gap length: ~0.04 units
- Short lines (<0.15) remain unbroken

**Best For**: Retro aesthetics, worn arcade look, special effects

---

## Comparison

| Property | ATARI | CINEMATRONICS | MIDWAY | SCANLINE |
|----------|-------|---------------|--------|----------|
| Advance | 1.0 | 0.85 | 1.1 | 1.0 |
| Corners | Square | Angular | Rounded | Square |
| Style | Utilitarian | Elegant | Friendly | Distressed |
| Best Use | Scores | Sci-fi | Action | Retro |

## Choosing a Font

```mermaid
flowchart TD
    Start[Choose Font] --> Q1{Game Era?}
    Q1 -->|Early 80s| Q2{Style?}
    Q1 -->|Late 70s| ATARI[AtariMini]
    Q1 -->|Special Effect| SCAN[VectorScanline]

    Q2 -->|Sleek| CINE[Cinematronics]
    Q2 -->|Friendly| MID[Midway]
    Q2 -->|Classic| ATARI
```

## See Also

- [[Getting Started]] - Installation and usage
- [[API Reference]] - Programmatic access
- [[Architecture]] - How fonts are implemented
