> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleParentSetMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleParentSetMode\_t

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
| `PARTICLE_SET_PARENT_NO` | `0` | `0x00` | `MPropertyFriendlyName`: "Set Self and Children" |
| `PARTICLE_SET_PARENT_IMMEDIATE` | `1` | `0x01` | `MPropertyFriendlyName`: "Set Immediate Parent, Self, and Children" |
| `PARTICLE_SET_PARENT_ROOT` | `2` | `0x02` | `MPropertyFriendlyName`: "Set Root of Particle System Downward" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_DistanceBetweenCPsToCP](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenCPsToCP) | `m_nSetParent` | particles | - |
| [C\_OP\_SetControlPointsToParticle](/cs2/dumped_data/schema/particles/C_OP_SetControlPointsToParticle) | `m_nSetParent` | particles | - |
| [C\_OP\_SetControlPointToCenter](/cs2/dumped_data/schema/particles/C_OP_SetControlPointToCenter) | `m_nSetParent` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleParentSetMode\_t](/deadlock/dumped_data/schema/particles/ParticleParentSetMode_t) | enum | identical |

