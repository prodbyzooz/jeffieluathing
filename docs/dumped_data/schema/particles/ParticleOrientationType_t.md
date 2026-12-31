> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleOrientationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleOrientationType\_t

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
| `PARTICLE_ORIENTATION_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `PARTICLE_ORIENTATION_VELOCITY` | `1` | `0x01` | `MPropertyFriendlyName`: "From Velocity" |
| `PARTICLE_ORIENTATION_NORMAL` | `2` | `0x02` | `MPropertyFriendlyName`: "From Normal" |
| `PARTICLE_ORIENTATION_ROTATION` | `4` | `0x04` | `MPropertyFriendlyName`: "From Rotations" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_SetChildControlPoints](/cs2/dumped_data/schema/particles/C_OP_SetChildControlPoints) | `m_nOrientation` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleOrientationType\_t](/deadlock/dumped_data/schema/particles/ParticleOrientationType_t) | enum | identical |

