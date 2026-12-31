> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAttributeList"
navbar: dynamic
asidebar: hide
---
# CAttributeList

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Attributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CEconItemAttribute](/cs2/dumped_data/schema/server/CEconItemAttribute)&gt; | 8 (0x08) | - | - | - |
| `m_pManager` | [CAttributeManager](/cs2/dumped_data/schema/server/CAttributeManager)? | 112 (0x70) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEconItemView](/cs2/dumped_data/schema/server/CEconItemView) | `m_AttributeList` | server | - |
| [CEconItemView](/cs2/dumped_data/schema/server/CEconItemView) | `m_NetworkedDynamicAttributes` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CAttributeList](/cs2/dumped_data/schema/client/CAttributeList) | class | - |
| Deadlock | server | [CAttributeList](/deadlock/dumped_data/schema/server/CAttributeList) | class | differs |

