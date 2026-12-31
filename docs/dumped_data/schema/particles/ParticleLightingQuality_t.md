> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleLightingQuality_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleLightingQuality\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_LIGHTING_PER_PARTICLE` | `0` | `0x00` | `MPropertyFriendlyName`: "Per-Particle Lighting" |
| `PARTICLE_LIGHTING_PER_VERTEX` | `1` | `0x01` | `MPropertyFriendlyName`: "Per-Vertex Lighting" |
| `PARTICLE_LIGHTING_OVERRIDE_POSITION` | `2` | `0x02` | `MPropertyFriendlyName`: "Override Position" |
| `PARTICLE_LIGHTING_OVERRIDE_COLOR` | `3` | `0x03` | `MPropertyFriendlyName`: "Override Color" |
| `PARTICLE_LIGHTING_ADD_EXTRA_LIGHT` | `4` | `0x04` | `MPropertyFriendlyName`: "Add Extra Lighting Color" |
| `PARTICLE_LIGHTING_PER_PIXEL` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Per-Pixel Lighting" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderSprites](/cs2/dumped_data/schema/particles/C_OP_RenderSprites) | `m_nLightingMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleLightingQuality\_t](/deadlock/dumped_data/schema/particles/ParticleLightingQuality_t) | enum | identical |

