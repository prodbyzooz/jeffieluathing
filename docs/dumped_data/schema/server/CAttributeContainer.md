> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAttributeContainer"
navbar: dynamic
asidebar: hide
---
# CAttributeContainer

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1080 (0x0438)`
- Size bytes: `1080`
- Parent: `CAttributeManager`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [CAttributeManager](/cs2/dumped_data/schema/server/CAttributeManager) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Item` | [CEconItemView](/cs2/dumped_data/schema/server/CEconItemView) | 80 (0x50) | - | - | - |

## Inherited Fields From CAttributeManager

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
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_AttributeManager` | server | - |
| [CEconEntity](/cs2/dumped_data/schema/server/CEconEntity) | `m_AttributeManager` | server | - |
| [CPlantedC4](/cs2/dumped_data/schema/server/CPlantedC4) | `m_AttributeManager` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_AttributeContainer](/cs2/dumped_data/schema/client/C_AttributeContainer) | class | - |
| Deadlock | server | [CAttributeContainer](/deadlock/dumped_data/schema/server/CAttributeContainer) | class | differs |

