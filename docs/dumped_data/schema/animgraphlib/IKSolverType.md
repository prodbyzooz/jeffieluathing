> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IKSolverType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# IKSolverType

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `IKSOLVER_Perlin` | `0` | `0x00` | `MPropertyFriendlyName`: "Perlin"<br />`MPropertyDescription`: "Classic perlin 2-bone solver" |
| `IKSOLVER_TwoBone` | `1` | `0x01` | `MPropertyFriendlyName`: "Two Bone"<br />`MPropertyDescription`: "2-bone solver that does not have singularities that Perlin does, and should be used as a default starting point for 2 bone solves." |
| `IKSOLVER_Fabrik` | `2` | `0x02` | `MPropertyFriendlyName`: "FABRIK"<br />`MPropertyDescription`: ""Forward And Backward Reaching Inverse Kinematics" solver - A solver that can handle any number of bones and works by iteratively solving for the position of each bone in the chain." |
| `IKSOLVER_DogLeg3Bone` | `3` | `0x03` | `MPropertyFriendlyName`: "Dog Leg (3-Bone)"<br />`MPropertyDescription`: "A 3-bone solver that uses two 2-bone solves under the hood to emulate a dog leg." |
| `IKSOLVER_CCD` | `4` | `0x04` | `MPropertyFriendlyName`: "CCD"<br />`MPropertyDescription`: "Cyclic Coordinate Descent solver - A solver that can handle any number of bones and works by iteratively solving for the rotation of each bone in the chain." |
| `IKSOLVER_COUNT` | `5` | `0x05` | `MPropertySuppressEnumerator` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FootLockPoseOpFixedSettings](/cs2/dumped_data/schema/animgraphlib/FootLockPoseOpFixedSettings) | `m_ikSolverType` | animgraphlib | - |
| [IKSolverSettings\_t](/cs2/dumped_data/schema/animgraphlib/IKSolverSettings_t) | `m_SolverType` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [IKSolverType](/deadlock/dumped_data/schema/animgraphlib/IKSolverType) | enum | identical |

