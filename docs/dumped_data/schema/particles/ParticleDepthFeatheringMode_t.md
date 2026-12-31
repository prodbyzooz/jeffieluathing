> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleDepthFeatheringMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleDepthFeatheringMode\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_DEPTH_FEATHERING_OFF` | `0` | `0x00` | `MPropertyFriendlyName`: "Off" |
| `PARTICLE_DEPTH_FEATHERING_ON_OPTIONAL` | `1` | `0x01` | `MPropertyFriendlyName`: "On (If Possible)" |
| `PARTICLE_DEPTH_FEATHERING_ON_REQUIRED` | `2` | `0x02` | `MPropertyFriendlyName`: "On (Required)" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nFeatheringMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleDepthFeatheringMode\_t](/deadlock/dumped_data/schema/particles/ParticleDepthFeatheringMode_t) | enum | identical |

