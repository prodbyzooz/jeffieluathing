> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ControlPointReference_t"
navbar: dynamic
asidebar: hide
---
# ControlPointReference\_t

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
| `m_controlPointNameString` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Control point" |
| `m_vOffsetFromControlPoint` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Offset from control point" |
| `m_bOffsetInLocalSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Use local space offset" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_CalculateVectorAttribute](/cs2/dumped_data/schema/particles/C_OP_CalculateVectorAttribute) | `m_nControlPointInput1` | particles | - |
| [C\_OP\_CalculateVectorAttribute](/cs2/dumped_data/schema/particles/C_OP_CalculateVectorAttribute) | `m_nControlPointInput2` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ControlPointReference\_t](/deadlock/dumped_data/schema/particles/ControlPointReference_t) | class | differs |

