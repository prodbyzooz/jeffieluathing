> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointDefinition_t"
navbar: dynamic
asidebar: hide
---
# PointDefinition\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Control point" |
| `m_bLocalCoords` | [boolean](/cs2/api_reference/lua/base#boolean) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Use local coordinates for offset" |
| `m_vOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Offset from control point" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_PointList](/cs2/dumped_data/schema/particles/C_INIT_PointList) | `m_pointList` | particles | - |
| [C\_OP\_LockToPointList](/cs2/dumped_data/schema/particles/C_OP_LockToPointList) | `m_pointList` | particles | - |
| [PointDefinitionWithTimeValues\_t](/cs2/dumped_data/schema/particles/PointDefinitionWithTimeValues_t) | - | particles | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [PointDefinition\_t](/deadlock/dumped_data/schema/particles/PointDefinition_t) | class | differs |

