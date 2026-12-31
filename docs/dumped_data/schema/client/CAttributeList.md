> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAttributeList"
navbar: dynamic
asidebar: hide
---
# CAttributeList

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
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
| `m_Attributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CEconItemAttribute](/cs2/dumped_data/schema/client/CEconItemAttribute)&gt; | 8 (0x08) | - | - | - |
| `m_pManager` | [CAttributeManager](/cs2/dumped_data/schema/client/CAttributeManager)? | 112 (0x70) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_EconItemView](/cs2/dumped_data/schema/client/C_EconItemView) | `m_AttributeList` | client | - |
| [C\_EconItemView](/cs2/dumped_data/schema/client/C_EconItemView) | `m_NetworkedDynamicAttributes` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CAttributeList](/cs2/dumped_data/schema/server/CAttributeList) | class | - |
| Deadlock | client | [CAttributeList](/deadlock/dumped_data/schema/client/CAttributeList) | class | differs |

