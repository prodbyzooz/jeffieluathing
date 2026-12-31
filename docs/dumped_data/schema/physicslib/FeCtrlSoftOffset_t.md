> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeCtrlSoftOffset_t"
navbar: dynamic
asidebar: hide
---
# FeCtrlSoftOffset\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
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
| `nCtrlParent` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nCtrlChild` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `vOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4 (0x04) | - | - | - |
| `flAlpha` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_CtrlSoftOffsets` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeCtrlSoftOffset\_t](/deadlock/dumped_data/schema/physicslib/FeCtrlSoftOffset_t) | class | differs |

