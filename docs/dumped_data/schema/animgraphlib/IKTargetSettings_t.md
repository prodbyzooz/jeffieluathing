> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IKTargetSettings_t"
navbar: dynamic
asidebar: hide
---
# IKTargetSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_TargetSource` | [IKTargetSource](/cs2/dumped_data/schema/animgraphlib/IKTargetSource) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Target Source"<br />`MPropertyAutoRebuildOnChange` |
| `m_Bone` | [IKBoneNameAndIndex\_t](/cs2/dumped_data/schema/animgraphlib/IKBoneNameAndIndex_t) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Bone"<br />`MPropertyAttrStateCallback` |
| `m_AnimgraphParameterNamePosition` | [AnimParamID](/cs2/dumped_data/schema/modellib/AnimParamID) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Animgraph Position Parameter"<br />`MPropertyAttributeChoiceName`: "VectorParameter"<br />`MPropertyAttrStateCallback` |
| `m_AnimgraphParameterNameOrientation` | [AnimParamID](/cs2/dumped_data/schema/modellib/AnimParamID) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Animgraph Orientation Parameter"<br />`MPropertyAttributeChoiceName`: "QuaternionParameter"<br />`MPropertyAttrStateCallback` |
| `m_TargetCoordSystem` | [IKTargetCoordinateSystem](/cs2/dumped_data/schema/animgraphlib/IKTargetCoordinateSystem) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Target Coords"<br />`MPropertyAttrStateCallback` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ChainToSolveData\_t](/cs2/dumped_data/schema/animgraphlib/ChainToSolveData_t) | `m_TargetSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [IKTargetSettings\_t](/deadlock/dumped_data/schema/animgraphlib/IKTargetSettings_t) | class | differs |

