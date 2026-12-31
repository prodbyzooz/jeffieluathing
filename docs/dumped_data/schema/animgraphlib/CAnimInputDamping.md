> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimInputDamping"
navbar: dynamic
asidebar: hide
---
# CAnimInputDamping

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Damping"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_speedFunction` | [DampingSpeedFunction](/cs2/dumped_data/schema/animgraphlib/DampingSpeedFunction) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Speed Function" |
| `m_fSpeedScale` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Speed Scale" |
| `m_fFallingSpeedScale` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Falling Speed Scale" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AimMatrixOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | `m_damping` | animgraphlib | - |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_damping` | animgraphlib | - |
| [CBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlendUpdateNode) | `m_damping` | animgraphlib | - |
| [CDampedValueUpdateItem](/cs2/dumped_data/schema/animgraphlib/CDampedValueUpdateItem) | `m_damping` | animgraphlib | - |
| [CDirectionalBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CDirectionalBlendUpdateNode) | `m_damping` | animgraphlib | - |
| [CFollowPathUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowPathUpdateNode) | `m_turnDamping` | animgraphlib | - |
| [CFootLockUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootLockUpdateNode) | `m_hipShiftDamping` | animgraphlib | - |
| [CFootLockUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootLockUpdateNode) | `m_rootHeightDamping` | animgraphlib | - |
| [CLeanMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeanMatrixUpdateNode) | `m_damping` | animgraphlib | - |
| [CMotionMatchingUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMotionMatchingUpdateNode) | `m_distanceScale_Damping` | animgraphlib | - |
| [CMovementComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CMovementComponentUpdater) | `m_facingDamping` | animgraphlib | - |
| [CMoverUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMoverUpdateNode) | `m_damping` | animgraphlib | - |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_damping` | animgraphlib | - |
| [CStopAtGoalUpdateNode](/cs2/dumped_data/schema/animgraphlib/CStopAtGoalUpdateNode) | `m_damping` | animgraphlib | - |
| [FootLockPoseOpFixedSettings](/cs2/dumped_data/schema/animgraphlib/FootLockPoseOpFixedSettings) | `m_hipDampingSettings` | animgraphlib | - |
| [LookAtOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/LookAtOpFixedSettings_t) | `m_damping` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimInputDamping](/deadlock/dumped_data/schema/animgraphlib/CAnimInputDamping) | class | differs |

