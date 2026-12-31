> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TextureControls_t"
navbar: dynamic
asidebar: hide
---
# TextureControls\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `2664 (0x0A68)`
- Size bytes: `2664`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRandomizeOffsets` | [boolean](/cs2/api_reference/lua/base#boolean) | 2632 (0x0A48) | - | - | `MPropertyFriendlyName`: "Randomize Initial Offset" |
| `m_bClampUVs` | [boolean](/cs2/api_reference/lua/base#boolean) | 2633 (0x0A49) | - | - | `MPropertyFriendlyName`: "Clamp UVs" |
| `m_nPerParticleBlend` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2636 (0x0A4C) | - | - | `MPropertyFriendlyName`: "per-particle scalar for blend" |
| `m_nPerParticleScale` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2640 (0x0A50) | - | - | `MPropertyFriendlyName`: "per-particle scalar for scale" |
| `m_nPerParticleOffsetU` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2644 (0x0A54) | - | - | `MPropertyFriendlyName`: "per-particle scalar for horizontal offset" |
| `m_nPerParticleOffsetV` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2648 (0x0A58) | - | - | `MPropertyFriendlyName`: "per-particle scalar for vertical offset" |
| `m_nPerParticleRotation` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2652 (0x0A5C) | - | - | `MPropertyFriendlyName`: "per-particle scalar for rotation" |
| `m_nPerParticleZoom` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2656 (0x0A60) | - | - | `MPropertyFriendlyName`: "per-particle scalar for zoom" |
| `m_nPerParticleDistortion` | [SpriteCardPerParticleScale\_t](/cs2/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | 2660 (0x0A64) | - | - | `MPropertyFriendlyName`: "per-particle scalar for distortion" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [TextureGroup\_t](/cs2/dumped_data/schema/particles/TextureGroup_t) | `m_TextureControls` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [TextureControls\_t](/deadlock/dumped_data/schema/particles/TextureControls_t) | class | differs |

