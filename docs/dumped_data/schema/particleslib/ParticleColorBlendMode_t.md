> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleColorBlendMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleColorBlendMode\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLEBLEND_DEFAULT` | `0` | `0x00` | `MPropertyFriendlyName`: "Replace" |
| `PARTICLEBLEND_OVERLAY` | `1` | `0x01` | `MPropertyFriendlyName`: "Overlay" |
| `PARTICLEBLEND_DARKEN` | `2` | `0x02` | `MPropertyFriendlyName`: "Darken" |
| `PARTICLEBLEND_LIGHTEN` | `3` | `0x03` | `MPropertyFriendlyName`: "Lighten" |
| `PARTICLEBLEND_MULTIPLY` | `4` | `0x04` | `MPropertyFriendlyName`: "Multiply" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_ColorLitPerParticle](/cs2/dumped_data/schema/particles/C_INIT_ColorLitPerParticle) | `m_nTintBlendMode` | particles | - |
| [C\_INIT\_RandomColor](/cs2/dumped_data/schema/particles/C_INIT_RandomColor) | `m_nTintBlendMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleColorBlendMode\_t](/deadlock/dumped_data/schema/particleslib/ParticleColorBlendMode_t) | enum | identical |

