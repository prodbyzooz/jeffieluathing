> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SpriteCardTextureType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SpriteCardTextureType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 11

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SPRITECARD_TEXTURE_DIFFUSE` | `0` | `0x00` | `MPropertyFriendlyName`: "Diffuse Texture" |
| `SPRITECARD_TEXTURE_ZOOM` | `1` | `0x01` | `MPropertyFriendlyName`: "Diffuse Infinite Zoom" |
| `SPRITECARD_TEXTURE_1D_COLOR_LOOKUP` | `2` | `0x02` | `MPropertyFriendlyName`: "1D Luminance to Color Lookup" |
| `SPRITECARD_TEXTURE_UVDISTORTION` | `3` | `0x03` | `MPropertyFriendlyName`: "UV Distortion" |
| `SPRITECARD_TEXTURE_UVDISTORTION_ZOOM` | `4` | `0x04` | `MPropertyFriendlyName`: "UV Distortion Infinite Zoom" |
| `SPRITECARD_TEXTURE_NORMALMAP` | `5` | `0x05` | `MPropertyFriendlyName`: "Normal Map" |
| `SPRITECARD_TEXTURE_ANIMMOTIONVEC` | `6` | `0x06` | `MPropertyFriendlyName`: "Animation Smoothing Motion Vector" |
| `SPRITECARD_TEXTURE_SPHERICAL_HARMONICS_A` | `7` | `0x07` | `MPropertyFriendlyName`: "Spherical Harmonics A" |
| `SPRITECARD_TEXTURE_SPHERICAL_HARMONICS_B` | `8` | `0x08` | `MPropertyFriendlyName`: "Spherical Harmonics B" |
| `SPRITECARD_TEXTURE_SPHERICAL_HARMONICS_C` | `9` | `0x09` | `MPropertyFriendlyName`: "Spherical Harmonics C" |
| `SPRITECARD_TEXTURE_DEPTH` | `10` | `0x0A` | `MPropertyFriendlyName`: "Depth Filter Map" |
| `SPRITECARD_TEXTURE_ILLUMINATION_GRADIENT` | `11` | `0x0B` | `MPropertyFriendlyName`: "Illumination Gradient" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [TextureGroup\_t](/cs2/dumped_data/schema/particles/TextureGroup_t) | `m_nTextureType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [SpriteCardTextureType\_t](/deadlock/dumped_data/schema/particles/SpriteCardTextureType_t) | enum | identical |

