> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAttributeManager"
navbar: dynamic
asidebar: hide
---
# CAttributeManager

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Providers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)&gt; | 8 (0x08) | - | - | - |
| `m_iReapplyProvisionParity` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_hOuter` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 36 (0x24) | - | - | - |
| `m_bPreventLoopback` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_ProviderType` | [attributeprovidertypes\_t](/cs2/dumped_data/schema/server/attributeprovidertypes_t) | 44 (0x2C) | - | - | - |
| `m_CachedResults` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAttributeManager.cached\_attribute\_float\_t](/cs2/dumped_data/schema/client/CAttributeManager::cached_attribute_float_t)&gt; | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_AttributeContainer](/cs2/dumped_data/schema/client/C_AttributeContainer) | - | client | class |
| [CAttributeList](/cs2/dumped_data/schema/client/CAttributeList) | `m_pManager` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CAttributeManager](/cs2/dumped_data/schema/server/CAttributeManager) | class | - |
| Deadlock | client | [CAttributeManager](/deadlock/dumped_data/schema/client/CAttributeManager) | class | differs |

