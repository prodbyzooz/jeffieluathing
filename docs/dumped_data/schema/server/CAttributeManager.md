> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAttributeManager"
navbar: dynamic
asidebar: hide
---
# CAttributeManager

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_Providers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 8 (0x08) | - | - | - |
| `m_iReapplyProvisionParity` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_hOuter` | [value.View](/cs2/api_reference/engine/value#valueview) | 36 (0x24) | - | - | - |
| `m_bPreventLoopback` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_ProviderType` | [attributeprovidertypes\_t](/cs2/dumped_data/schema/server/attributeprovidertypes_t) | 44 (0x2C) | - | - | - |
| `m_CachedResults` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;server.CAttributeManager.cached\_attribute\_float\_t&gt; | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAttributeContainer](/cs2/dumped_data/schema/server/CAttributeContainer) | - | server | class |
| [CAttributeList](/cs2/dumped_data/schema/server/CAttributeList) | `m_pManager` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CAttributeManager](/cs2/dumped_data/schema/client/CAttributeManager) | class | - |
| Deadlock | server | [CAttributeManager](/deadlock/dumped_data/schema/server/CAttributeManager) | class | differs |

