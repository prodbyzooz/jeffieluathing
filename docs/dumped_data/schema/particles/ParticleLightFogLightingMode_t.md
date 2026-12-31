> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleLightFogLightingMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleLightFogLightingMode\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_LIGHT_FOG_LIGHTING_MODE_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `PARTICLE_LIGHT_FOG_LIGHTING_MODE_DYNAMIC` | `2` | `0x02` | `MPropertyFriendlyName`: "Dynamic Fog with Shadows" |
| `PARTICLE_LIGHT_FOG_LIGHTING_MODE_DYNAMIC_NOSHADOWS` | `4` | `0x04` | `MPropertyFriendlyName`: "Dynamic Fog No Shadows" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderLightBeam](/cs2/dumped_data/schema/particles/C_OP_RenderLightBeam) | `m_nFogLightingMode` | particles | - |
| [C\_OP\_RenderStandardLight](/cs2/dumped_data/schema/particles/C_OP_RenderStandardLight) | `m_nFogLightingMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleLightFogLightingMode\_t](/deadlock/dumped_data/schema/particles/ParticleLightFogLightingMode_t) | enum | identical |

