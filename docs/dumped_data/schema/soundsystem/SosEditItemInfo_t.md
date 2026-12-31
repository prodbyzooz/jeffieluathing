> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SosEditItemInfo_t"
navbar: dynamic
asidebar: hide
---
# SosEditItemInfo\_t

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `itemType` | [SosEditItemType\_t](/cs2/dumped_data/schema/soundsystem/SosEditItemType_t) | 0 (0x00) | - | - | - |
| `itemName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `itemTypeName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `itemKVString` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `itemPos` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SelectedEditItemInfo\_t](/cs2/dumped_data/schema/soundsystem/SelectedEditItemInfo_t) | `m_EditItems` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SosEditItemInfo\_t](/deadlock/dumped_data/schema/soundsystem/SosEditItemInfo_t) | class | differs |

