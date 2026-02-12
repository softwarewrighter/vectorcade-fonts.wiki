# vectorcade-fonts

Vector stroke fonts for the VectorCade arcade game platform.

## Overview

This crate provides distinct vector font styles for rendering text in classic arcade game aesthetics. Each font is designed to evoke the look and feel of different arcade manufacturers and eras.

```mermaid
graph LR
    subgraph vectorcade-fonts
        A[AtariMini]
        B[Cinematronics]
        C[Midway]
        D[VectorScanline]
    end

    R[FontRegistry] --> A
    R --> B
    R --> C
    R --> D

    G[Games] --> R
    G --> |DrawCmd::Text| Renderer
    Renderer --> |glyph_paths| R
```

## Font Styles

| Font | Aesthetic | Inspired By |
|------|-----------|-------------|
| **AtariMini** | Boxy, utilitarian | Asteroids, Lunar Lander |
| **Cinematronics** | Thin, angular, 45° diagonals | Star Castle, Armor Attack |
| **Midway** | Rounded, wider proportions | Omega Race |
| **VectorScanline** | Broken segments, CRT phosphor effect | Worn arcade monitors |

## Quick Links

- [[Getting Started]] - Installation and basic usage
- [[Font Styles]] - Detailed description of each font
- [[Architecture]] - Technical design and module structure
- [[API Reference]] - Complete API documentation
- [[Integration]] - Using with vectorcade-games and renderers

## Character Coverage

All fonts support:
- Digits: `0-9`
- Letters: `A-Z` (uppercase)
- Punctuation: space, `.`, `,`, `:`, `-`

## Repository

- [Source Code](https://github.com/softwarewrighter/vectorcade-fonts)
- [Issues](https://github.com/softwarewrighter/vectorcade-fonts/issues)
