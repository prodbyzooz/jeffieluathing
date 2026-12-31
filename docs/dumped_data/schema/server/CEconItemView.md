> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEconItemView"
navbar: dynamic
asidebar: hide
---
# CEconItemView

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1000 (0x03E8)`
- Size bytes: `1000`
- Parent: `IEconItemInterface`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IEconItemInterface](/cs2/dumped_data/schema/server/IEconItemInterface) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iItemDefinitionIndex` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_iEntityQuality` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_iEntityLevel` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_iItemID` | [integer](/cs2/api_reference/lua/base#integer) | 72 (0x48) | - | - | - |
| `m_iItemIDHigh` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_iItemIDLow` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_iAccountID` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_iInventoryPosition` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_bInitialized` | [boolean](/cs2/api_reference/lua/base#boolean) | 104 (0x68) | - | - | - |
| `m_AttributeList` | [CAttributeList](/cs2/dumped_data/schema/server/CAttributeList) | 112 (0x70) | - | - | - |
| `m_NetworkedDynamicAttributes` | [CAttributeList](/cs2/dumped_data/schema/server/CAttributeList) | 232 (0xE8) | - | - | - |
| `m_szCustomName` | [string](/cs2/api_reference/lua/base#string) | 352 (0x0160) | - | - | - |
| `m_szCustomNameOverride` | [string](/cs2/api_reference/lua/base#string) | 513 (0x0201) | - | - | - |
| `m_szCustomNameOverride2` | [string](/cs2/api_reference/lua/base#string) | 674 (0x02A2) | - | - | - |
| `m_szCustomNameOverride3` | [string](/cs2/api_reference/lua/base#string) | 835 (0x0343) | - | - | - |

## Inherited Fields From IEconItemInterface

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAttributeContainer](/cs2/dumped_data/schema/server/CAttributeContainer) | `m_Item` | server | - |
| [CCSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/server/CCSGO_TeamPreviewCharacterPosition) | `m_agentItem` | server | - |
| [CCSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/server/CCSGO_TeamPreviewCharacterPosition) | `m_glovesItem` | server | - |
| [CCSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/server/CCSGO_TeamPreviewCharacterPosition) | `m_weaponItem` | server | - |
| [CCSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/server/CCSGO_TeamPreviewCharacterPosition) | `m_petItem` | server | - |
| [CCSPlayerController\_InventoryServices.NetworkedLoadoutSlot\_t](/cs2/dumped_data/schema/server/CCSPlayerController_InventoryServices::NetworkedLoadoutSlot_t) | `pItem` | server | - |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_EconGloves` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_EconItemView](/cs2/dumped_data/schema/client/C_EconItemView) | class | - |
| Deadlock | server | [CEconItemView](/deadlock/dumped_data/schema/server/CEconItemView) | class | differs |

