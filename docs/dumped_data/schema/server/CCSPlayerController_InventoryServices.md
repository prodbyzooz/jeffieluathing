> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_InventoryServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_InventoryServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `4128 (0x1020)`
- Size bytes: `4128`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_unMusicID` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_rank` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[MedalRank\_t](/cs2/dumped_data/schema/server/MedalRank_t), 6&gt; | 68 (0x44) | - | - | - |
| `m_nPersonaDataPublicLevel` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_nPersonaDataPublicCommendsLeader` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_nPersonaDataPublicCommendsTeacher` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_nPersonaDataPublicCommendsFriendly` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_nPersonaDataXpTrailLevel` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_unEquippedPlayerSprayIDs` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 1&gt; | 3976 (0x0F88) | - | - | - |
| `m_unCurrentLoadoutHash` | [integer](/cs2/api_reference/lua/base#integer) | 3984 (0x0F90) | - | - | - |
| `m_vecServerAuthoritativeWeaponSlots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ServerAuthoritativeWeaponSlot\_t](/cs2/dumped_data/schema/server/ServerAuthoritativeWeaponSlot_t)&gt; | 3992 (0x0F98) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | `m_pInventoryServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/client/CCSPlayerController_InventoryServices) | class | - |

