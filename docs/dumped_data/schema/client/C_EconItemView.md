> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_EconItemView"
navbar: dynamic
asidebar: hide
---
# C\_EconItemView

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1456 (0x05B0)`
- Size bytes: `1456`
- Parent: `IEconItemInterface`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IEconItemInterface](/cs2/dumped_data/schema/server/IEconItemInterface) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bInventoryImageRgbaRequested` | [boolean](/cs2/api_reference/lua/base#boolean) | 96 (0x60) | - | - | - |
| `m_bInventoryImageTriedCache` | [boolean](/cs2/api_reference/lua/base#boolean) | 97 (0x61) | - | - | - |
| `m_nInventoryImageRgbaWidth` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_nInventoryImageRgbaHeight` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_szCurrentLoadCachedFileName` | [string](/cs2/api_reference/lua/base#string) | 136 (0x88) | - | - | - |
| `m_bRestoreCustomMaterialAfterPrecache` | [boolean](/cs2/api_reference/lua/base#boolean) | 440 (0x01B8) | - | - | - |
| `m_iItemDefinitionIndex` | [number](/cs2/api_reference/lua/base#number) | 442 (0x01BA) | - | - | - |
| `m_iEntityQuality` | [number](/cs2/api_reference/lua/base#number) | 444 (0x01BC) | - | - | - |
| `m_iEntityLevel` | [number](/cs2/api_reference/lua/base#number) | 448 (0x01C0) | - | - | - |
| `m_iItemID` | [integer](/cs2/api_reference/lua/base#integer) | 456 (0x01C8) | - | - | - |
| `m_iItemIDHigh` | [number](/cs2/api_reference/lua/base#number) | 464 (0x01D0) | - | - | - |
| `m_iItemIDLow` | [number](/cs2/api_reference/lua/base#number) | 468 (0x01D4) | - | - | - |
| `m_iAccountID` | [number](/cs2/api_reference/lua/base#number) | 472 (0x01D8) | - | - | - |
| `m_iInventoryPosition` | [number](/cs2/api_reference/lua/base#number) | 476 (0x01DC) | - | - | - |
| `m_bInitialized` | [boolean](/cs2/api_reference/lua/base#boolean) | 488 (0x01E8) | - | - | - |
| `m_bDisallowSOC` | [boolean](/cs2/api_reference/lua/base#boolean) | 489 (0x01E9) | - | - | - |
| `m_bIsStoreItem` | [boolean](/cs2/api_reference/lua/base#boolean) | 490 (0x01EA) | - | - | - |
| `m_bIsTradeItem` | [boolean](/cs2/api_reference/lua/base#boolean) | 491 (0x01EB) | - | - | - |
| `m_iEntityQuantity` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | - |
| `m_iRarityOverride` | [number](/cs2/api_reference/lua/base#number) | 496 (0x01F0) | - | - | - |
| `m_iQualityOverride` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | - |
| `m_iOriginOverride` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | - |
| `m_ubStyleOverride` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | - |
| `m_unClientFlags` | [number](/cs2/api_reference/lua/base#number) | 509 (0x01FD) | - | - | - |
| `m_AttributeList` | [CAttributeList](/cs2/dumped_data/schema/client/CAttributeList) | 520 (0x0208) | - | - | - |
| `m_NetworkedDynamicAttributes` | [CAttributeList](/cs2/dumped_data/schema/client/CAttributeList) | 640 (0x0280) | - | - | - |
| `m_szCustomName` | [string](/cs2/api_reference/lua/base#string) | 760 (0x02F8) | - | - | - |
| `m_szCustomNameOverride` | [string](/cs2/api_reference/lua/base#string) | 921 (0x0399) | - | - | - |
| `m_szCustomNameOverride2` | [string](/cs2/api_reference/lua/base#string) | 1082 (0x043A) | - | - | - |
| `m_szCustomNameOverride3` | [string](/cs2/api_reference/lua/base#string) | 1243 (0x04DB) | - | - | - |
| `m_bInitializedTags` | [boolean](/cs2/api_reference/lua/base#boolean) | 1448 (0x05A8) | - | - | - |

## Inherited Fields From IEconItemInterface

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_AttributeContainer](/cs2/dumped_data/schema/client/C_AttributeContainer) | `m_Item` | client | - |
| [C\_CSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/client/C_CSGO_TeamPreviewCharacterPosition) | `m_agentItem` | client | - |
| [C\_CSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/client/C_CSGO_TeamPreviewCharacterPosition) | `m_glovesItem` | client | - |
| [C\_CSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/client/C_CSGO_TeamPreviewCharacterPosition) | `m_weaponItem` | client | - |
| [C\_CSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/client/C_CSGO_TeamPreviewCharacterPosition) | `m_petItem` | client | - |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_EconGloves` | client | - |
| [CCSPlayerController\_InventoryServices.NetworkedLoadoutSlot\_t](/cs2/dumped_data/schema/client/CCSPlayerController_InventoryServices::NetworkedLoadoutSlot_t) | `pItem` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CEconItemView](/cs2/dumped_data/schema/server/CEconItemView) | class | - |
| Deadlock | client | [C\_EconItemView](/deadlock/dumped_data/schema/client/C_EconItemView) | class | differs |

