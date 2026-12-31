> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimVectorSource"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimVectorSource

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 13

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MoveDirection` | `0` | `0x00` | `MPropertyFriendlyName`: "Move Direction" |
| `FacingPosition` | `1` | `0x01` | `MPropertyFriendlyName`: "Facing Position" |
| `LookDirection` | `2` | `0x02` | `MPropertyFriendlyName`: "Look Direction" |
| `VectorParameter` | `3` | `0x03` | `MPropertyFriendlyName`: "Parameter" |
| `WayPointDirection` | `4` | `0x04` | `MPropertyFriendlyName`: "Waypoint Direction" |
| `Acceleration` | `5` | `0x05` | `MPropertyFriendlyName`: "Acceleration" |
| `SlopeNormal` | `6` | `0x06` | `MPropertyFriendlyName`: "Slope Normal" |
| `SlopeNormal_WorldSpace` | `7` | `0x07` | `MPropertyFriendlyName`: "Slope Normal World Space" |
| `LookTarget` | `8` | `0x08` | `MPropertyFriendlyName`: "Look Target" |
| `LookTarget_WorldSpace` | `9` | `0x09` | `MPropertyFriendlyName`: "Look Target World Space" |
| `WayPointPosition` | `10` | `0x0A` | `MPropertyFriendlyName`: "Waypoint Position" |
| `GoalPosition` | `11` | `0x0B` | `MPropertyFriendlyName`: "Goal Position" |
| `RootMotionVelocity` | `12` | `0x0C` | `MPropertyFriendlyName`: "Root Motion Velocity" |
| `ManualTarget_WorldSpace` | `13` | `0x0D` | `MPropertyFriendlyName`: "Manual Target World Space" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAimMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimMatrixUpdateNode) | `m_target` | animgraphlib | - |
| [CLeanMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeanMatrixUpdateNode) | `m_blendSource` | animgraphlib | - |
| [CLookAtUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLookAtUpdateNode) | `m_target` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AnimVectorSource](/deadlock/dumped_data/schema/animgraphlib/AnimVectorSource) | enum | identical |

