> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_InventoryServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_InventoryServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `240 (0xF0)`
- Size bytes: `240`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecNetworkableLoadout` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CCSPlayerController\_InventoryServices.NetworkedLoadoutSlot\_t](/cs2/dumped_data/schema/client/CCSPlayerController_InventoryServices::NetworkedLoadoutSlot_t)&gt; | 64 (0x40) | - | - | - |
| `m_unMusicID` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_rank` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[MedalRank\_t](/cs2/dumped_data/schema/server/MedalRank_t), 6&gt; | 92 (0x5C) | - | - | - |
| `m_nPersonaDataPublicLevel` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_nPersonaDataPublicCommendsLeader` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_nPersonaDataPublicCommendsTeacher` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_nPersonaDataPublicCommendsFriendly` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_nPersonaDataXpTrailLevel` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_vecServerAuthoritativeWeaponSlots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ServerAuthoritativeWeaponSlot\_t](/cs2/dumped_data/schema/client/ServerAuthoritativeWeaponSlot_t)&gt; | 136 (0x88) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController) | `m_pInventoryServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/server/CCSPlayerController_InventoryServices) | class | - |

