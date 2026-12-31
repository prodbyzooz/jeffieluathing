> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EIKEndEffectorRotationFixUpMode"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EIKEndEffectorRotationFixUpMode

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | `MPropertyFriendlyName`: "None"<br />`MPropertyDescription`: "However the end effector ends up after the solve, it's rotation will remain unchanged." |
| `MatchTargetOrientation` | `1` | `0x01` | `MPropertyFriendlyName`: "Match Target Orientation"<br />`MPropertyDescription`: "The targets orientation will be stamped onto the end effector." |
| `LookAtTargetForward` | `2` | `0x02` | `MPropertyFriendlyName`: "Look At Target Forward"<br />`MPropertyDescription`: "The targets forward vector will be used to build a look orientation while preserving the rotation of the end effector after the solve as much as possible." |
| `MaintainParentOrientation` | `3` | `0x03` | `MPropertyFriendlyName`: "Maintain Parent Orientation"<br />`MPropertyDescription`: "Use the parent bone's orientation as the end effector's orientation." |
| `Count` | `4` | `0x04` | `MPropertySuppressEnumerator` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [IKSolverSettings\_t](/cs2/dumped_data/schema/animgraphlib/IKSolverSettings_t) | `m_EndEffectorRotationFixUpMode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [EIKEndEffectorRotationFixUpMode](/deadlock/dumped_data/schema/animgraphlib/EIKEndEffectorRotationFixUpMode) | enum | identical |

