> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleOrientationSetMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleOrientationSetMode\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_ORIENTATION_SET_FROM_VELOCITY` | `0` | `0x00` | `MPropertyFriendlyName`: "Set From Velocity" |
| `PARTICLE_ORIENTATION_SET_FROM_NORMAL` | `1` | `0x01` | `MPropertyFriendlyName`: "Set From Normal" |
| `PARTICLE_ORIENTATION_SET_FROM_ROTATIONS` | `2` | `0x02` | `MPropertyFriendlyName`: "Set From Rotations" |
| `PARTICLE_ORIENTATION_SET_NONE` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Don't Set" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_SetControlPointsToParticle](/cs2/dumped_data/schema/particles/C_OP_SetControlPointsToParticle) | `m_nOrientationMode` | particles | - |
| [CPAssignment\_t](/cs2/dumped_data/schema/particles/CPAssignment_t) | `m_nOrientationMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleOrientationSetMode\_t](/deadlock/dumped_data/schema/particles/ParticleOrientationSetMode_t) | enum | identical |

