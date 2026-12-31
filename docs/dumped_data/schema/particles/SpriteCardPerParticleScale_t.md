> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SpriteCardPerParticleScale_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SpriteCardPerParticleScale\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 13

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SPRITECARD_TEXTURE_PP_SCALE_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `SPRITECARD_TEXTURE_PP_SCALE_PARTICLE_AGE` | `1` | `0x01` | `MPropertyFriendlyName`: "Animation Time" |
| `SPRITECARD_TEXTURE_PP_SCALE_ANIMATION_FRAME` | `2` | `0x02` | `MPropertyFriendlyName`: "Animation Frame" |
| `SPRITECARD_TEXTURE_PP_SCALE_SHADER_EXTRA_DATA1` | `3` | `0x03` | `MPropertyFriendlyName`: "Shader Extra Data 1" |
| `SPRITECARD_TEXTURE_PP_SCALE_SHADER_EXTRA_DATA2` | `4` | `0x04` | `MPropertyFriendlyName`: "Shader Extra Data 2" |
| `SPRITECARD_TEXTURE_PP_SCALE_PARTICLE_ALPHA` | `5` | `0x05` | `MPropertyFriendlyName`: "Alpha" |
| `SPRITECARD_TEXTURE_PP_SCALE_SHADER_RADIUS` | `6` | `0x06` | `MPropertyFriendlyName`: "Radius" |
| `SPRITECARD_TEXTURE_PP_SCALE_ROLL` | `7` | `0x07` | `MPropertyFriendlyName`: "Roll" |
| `SPRITECARD_TEXTURE_PP_SCALE_YAW` | `8` | `0x08` | `MPropertyFriendlyName`: "Yaw" |
| `SPRITECARD_TEXTURE_PP_SCALE_PITCH` | `9` | `0x09` | `MPropertyFriendlyName`: "Pitch" |
| `SPRITECARD_TEXTURE_PP_SCALE_RANDOM` | `10` | `0x0A` | `MPropertyFriendlyName`: "Random 0 - 1 Value" |
| `SPRITECARD_TEXTURE_PP_SCALE_NEG_RANDOM` | `11` | `0x0B` | `MPropertyFriendlyName`: "Random -1 - 1 Value" |
| `SPRITECARD_TEXTURE_PP_SCALE_RANDOM_TIME` | `12` | `0x0C` | `MPropertyFriendlyName`: "Random 0 - 1 x Time" |
| `SPRITECARD_TEXTURE_PP_SCALE_NEG_RANDOM_TIME` | `13` | `0x0D` | `MPropertyFriendlyName`: "Random -1 - 1 x Time" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nPerParticleAlphaReference` | particles | - |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nPerParticleAlphaRefWindow` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleBlend` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleScale` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleOffsetU` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleOffsetV` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleRotation` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleZoom` | particles | - |
| [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | `m_nPerParticleDistortion` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [SpriteCardPerParticleScale\_t](/deadlock/dumped_data/schema/particles/SpriteCardPerParticleScale_t) | enum | identical |

