> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleEntityPos_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleEntityPos\_t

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
| `PARTICLE_ABS_ORIGIN` | `0` | `0x00` | `MPropertyFriendlyName`: "Abs Origin" |
| `PARTICLE_WORLDSPACE_CENTER` | `1` | `0x01` | `MPropertyFriendlyName`: "Worldspace Center" |
| `PARTICLE_EYES` | `2` | `0x02` | `MPropertyFriendlyName`: "Eyes" |
| `PARTICLE_FLASHLIGHT` | `3` | `0x03` | `MPropertyFriendlyName`: "Flashlight" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_SetControlPointToPlayer](/cs2/dumped_data/schema/particles/C_OP_SetControlPointToPlayer) | `m_nPosition` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleEntityPos\_t](/deadlock/dumped_data/schema/particles/ParticleEntityPos_t) | enum | identical |

