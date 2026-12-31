> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleTraceSet_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleTraceSet\_t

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
| `PARTICLE_TRACE_SET_ALL` | `0` | `0x00` | `MPropertyFriendlyName`: "Everything" |
| `PARTICLE_TRACE_SET_STATIC` | `1` | `0x01` | `MPropertyFriendlyName`: "Static World Only" |
| `PARTICLE_TRACE_SET_STATIC_AND_KEYFRAMED` | `2` | `0x02` | `MPropertyFriendlyName`: "Static World and Kinematic/Keyframed Only" |
| `PARTICLE_TRACE_SET_DYNAMIC` | `3` | `0x03` | `MPropertyFriendlyName`: "Dynamic Entities Only" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_DistanceToCPInit](/cs2/dumped_data/schema/particles/C_INIT_DistanceToCPInit) | `m_nTraceSet` | particles | - |
| [C\_INIT\_InitialRepulsionVelocity](/cs2/dumped_data/schema/particles/C_INIT_InitialRepulsionVelocity) | `m_nTraceSet` | particles | - |
| [C\_INIT\_LifespanFromVelocity](/cs2/dumped_data/schema/particles/C_INIT_LifespanFromVelocity) | `m_nTraceSet` | particles | - |
| [C\_INIT\_PositionPlaceOnGround](/cs2/dumped_data/schema/particles/C_INIT_PositionPlaceOnGround) | `m_nTraceSet` | particles | - |
| [C\_INIT\_SkyVisCull](/cs2/dumped_data/schema/particles/C_INIT_SkyVisCull) | `m_nTraceSet` | particles | - |
| [C\_OP\_DistanceBetweenCPsToCP](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenCPsToCP) | `m_nTraceSet` | particles | - |
| [C\_OP\_DistanceBetweenTransforms](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenTransforms) | `m_nTraceSet` | particles | - |
| [C\_OP\_DistanceToTransform](/cs2/dumped_data/schema/particles/C_OP_DistanceToTransform) | `m_nTraceSet` | particles | - |
| [C\_OP\_MovementPlaceOnGround](/cs2/dumped_data/schema/particles/C_OP_MovementPlaceOnGround) | `m_nTraceSet` | particles | - |
| [C\_OP\_SetControlPointToImpactPoint](/cs2/dumped_data/schema/particles/C_OP_SetControlPointToImpactPoint) | `m_nTraceSet` | particles | - |
| [C\_OP\_SetCPOrientationToGroundNormal](/cs2/dumped_data/schema/particles/C_OP_SetCPOrientationToGroundNormal) | `m_nTraceSet` | particles | - |
| [C\_OP\_WorldTraceConstraint](/cs2/dumped_data/schema/particles/C_OP_WorldTraceConstraint) | `m_nTraceSet` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleTraceSet\_t](/deadlock/dumped_data/schema/particles/ParticleTraceSet_t) | enum | identical |

