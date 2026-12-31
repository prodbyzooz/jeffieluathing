> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_AttributeContainer"
navbar: dynamic
asidebar: hide
---
# C\_AttributeContainer

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1552 (0x0610)`
- Size bytes: `1552`
- Parent: `CAttributeManager`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [CAttributeManager](/cs2/dumped_data/schema/client/CAttributeManager) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Item` | [C\_EconItemView](/cs2/dumped_data/schema/client/C_EconItemView) | 80 (0x50) | - | - | - |
| `m_iExternalItemProviderRegisteredToken` | [number](/cs2/api_reference/lua/base#number) | 1536 (0x0600) | - | - | - |
| `m_ullRegisteredAsItemID` | [integer](/cs2/api_reference/lua/base#integer) | 1544 (0x0608) | - | - | - |

## Inherited Fields From CAttributeManager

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
| [C\_Chicken](/cs2/dumped_data/schema/client/C_Chicken) | `m_AttributeManager` | client | - |
| [C\_EconEntity](/cs2/dumped_data/schema/client/C_EconEntity) | `m_AttributeManager` | client | - |
| [C\_PlantedC4](/cs2/dumped_data/schema/client/C_PlantedC4) | `m_AttributeManager` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CAttributeContainer](/cs2/dumped_data/schema/server/CAttributeContainer) | class | - |
| Deadlock | client | [CAttributeContainer](/deadlock/dumped_data/schema/client/CAttributeContainer) | class | differs |

