> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleColorBlendType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleColorBlendType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 12

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_COLOR_BLEND_MULTIPLY` | `0` | `0x00` | `MPropertyFriendlyName`: "Multiply" |
| `PARTICLE_COLOR_BLEND_MULTIPLY2X` | `1` | `0x01` | `MPropertyFriendlyName`: "Multiply x2" |
| `PARTICLE_COLOR_BLEND_DIVIDE` | `2` | `0x02` | `MPropertyFriendlyName`: "Divide" |
| `PARTICLE_COLOR_BLEND_ADD` | `3` | `0x03` | `MPropertyFriendlyName`: "Add" |
| `PARTICLE_COLOR_BLEND_SUBTRACT` | `4` | `0x04` | `MPropertyFriendlyName`: "Subtract" |
| `PARTICLE_COLOR_BLEND_MOD2X` | `5` | `0x05` | `MPropertyFriendlyName`: "Mod2X" |
| `PARTICLE_COLOR_BLEND_SCREEN` | `6` | `0x06` | `MPropertyFriendlyName`: "Screen" |
| `PARTICLE_COLOR_BLEND_MAX` | `7` | `0x07` | `MPropertyFriendlyName`: "Lighten" |
| `PARTICLE_COLOR_BLEND_MIN` | `8` | `0x08` | `MPropertyFriendlyName`: "Darken" |
| `PARTICLE_COLOR_BLEND_REPLACE` | `9` | `0x09` | `MPropertyFriendlyName`: "Replace" |
| `PARTICLE_COLOR_BLEND_AVERAGE` | `10` | `0x0A` | `MPropertyFriendlyName`: "Average" |
| `PARTICLE_COLOR_BLEND_NEGATE` | `11` | `0x0B` | `MPropertyFriendlyName`: "Negate" |
| `PARTICLE_COLOR_BLEND_LUMINANCE` | `12` | `0x0C` | `MPropertyFriendlyName`: "Luminance" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_ClientPhysics](/cs2/dumped_data/schema/particles/C_OP_ClientPhysics) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderCables](/cs2/dumped_data/schema/particles/C_OP_RenderCables) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderDeferredLight](/cs2/dumped_data/schema/particles/C_OP_RenderDeferredLight) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderLightBeam](/cs2/dumped_data/schema/particles/C_OP_RenderLightBeam) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderMaterialProxy](/cs2/dumped_data/schema/particles/C_OP_RenderMaterialProxy) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderModels](/cs2/dumped_data/schema/particles/C_OP_RenderModels) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderOmni2Light](/cs2/dumped_data/schema/particles/C_OP_RenderOmni2Light) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderProjected](/cs2/dumped_data/schema/particles/C_OP_RenderProjected) | `m_nColorBlendType` | particles | - |
| [C\_OP\_RenderStandardLight](/cs2/dumped_data/schema/particles/C_OP_RenderStandardLight) | `m_nColorBlendType` | particles | - |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nColorBlendType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleColorBlendType\_t](/deadlock/dumped_data/schema/particleslib/ParticleColorBlendType_t) | enum | identical |

