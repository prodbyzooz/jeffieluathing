> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IKSolverSettings_t"
navbar: dynamic
asidebar: hide
---
# IKSolverSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SolverType` | [IKSolverType](/cs2/dumped_data/schema/animgraphlib/IKSolverType) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Solver Type"<br />`MPropertyAutoRebuildOnChange` |
| `m_nNumIterations` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Num Iterations"<br />`MPropertyAttrStateCallback` |
| `m_EndEffectorRotationFixUpMode` | [EIKEndEffectorRotationFixUpMode](/cs2/dumped_data/schema/animgraphlib/EIKEndEffectorRotationFixUpMode) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "End Effector Rotation Behaviour" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ChainToSolveData\_t](/cs2/dumped_data/schema/animgraphlib/ChainToSolveData_t) | `m_SolverSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [IKSolverSettings\_t](/deadlock/dumped_data/schema/animgraphlib/IKSolverSettings_t) | class | differs |

