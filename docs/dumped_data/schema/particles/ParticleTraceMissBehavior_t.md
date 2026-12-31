> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleTraceMissBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleTraceMissBehavior\_t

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
| `PARTICLE_TRACE_MISS_BEHAVIOR_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "Do Nothing" |
| `PARTICLE_TRACE_MISS_BEHAVIOR_KILL` | `1` | `0x01` | `MPropertyFriendlyName`: "Kill Particle" |
| `PARTICLE_TRACE_MISS_BEHAVIOR_TRACE_END` | `2` | `0x02` | `MPropertyFriendlyName`: "Place Particle at Trace End" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_PositionPlaceOnGround](/cs2/dumped_data/schema/particles/C_INIT_PositionPlaceOnGround) | `m_nTraceMissBehavior` | particles | - |
| [C\_OP\_MovementPlaceOnGround](/cs2/dumped_data/schema/particles/C_OP_MovementPlaceOnGround) | `m_nTraceMissBehavior` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleTraceMissBehavior\_t](/deadlock/dumped_data/schema/particles/ParticleTraceMissBehavior_t) | enum | identical |

