> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEntityComponentHelper"
navbar: dynamic
asidebar: hide
---
# CEntityComponentHelper

Schema class in module `entity2`.

## Summary

- Kind: `class`
- Module: `entity2`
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
| `m_flags` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_pInfo` | [EntComponentInfo\_t](/cs2/dumped_data/schema/entity2/EntComponentInfo_t)? | 16 (0x10) | - | - | - |
| `m_nPriority` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_pNext` | [CEntityComponentHelper](/cs2/dumped_data/schema/entity2/CEntityComponentHelper)? | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EntComponentInfo\_t](/cs2/dumped_data/schema/entity2/EntComponentInfo_t) | `m_pBaseClassComponentHelper` | entity2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | entity2 | [CEntityComponentHelper](/deadlock/dumped_data/schema/entity2/CEntityComponentHelper) | class | differs |

