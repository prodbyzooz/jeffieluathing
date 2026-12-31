> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleVolumetricSmokeType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleVolumetricSmokeType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_VOLUMETRIC_SMOKE_TYPE_EMISSION` | `0` | `0x00` | `MPropertyFriendlyName`: "Emission" |
| `PARTICLE_VOLUMETRIC_SMOKE_TYPE_SINK` | `1` | `0x01` | `MPropertyFriendlyName`: "Sink" |
| `PARTICLE_VOLUMETRIC_SMOKE_TYPE_REPEL` | `2` | `0x02` | `MPropertyFriendlyName`: "Repel" |
| `PARTICLE_VOLUMETRIC_SMOKE_TYPE_TRACE` | `3` | `0x03` | `MPropertyFriendlyName`: "Trace" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderVolumetricEmitter](/cs2/dumped_data/schema/particles/C_OP_RenderVolumetricEmitter) | `m_nType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleVolumetricSmokeType\_t](/deadlock/dumped_data/schema/particles/ParticleVolumetricSmokeType_t) | enum | identical |

