> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRemapValueUpdateItem"
navbar: dynamic
asidebar: hide
---
# CRemapValueUpdateItem

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_hParamIn` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 0 (0x00) | - | - | - |
| `m_hParamOut` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 2 (0x02) | - | - | - |
| `m_flMinInputValue` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flMaxInputValue` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flMinOutputValue` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flMaxOutputValue` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRemapValueComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CRemapValueComponentUpdater) | `m_items` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CRemapValueUpdateItem](/deadlock/dumped_data/schema/animgraphlib/CRemapValueUpdateItem) | class | differs |

