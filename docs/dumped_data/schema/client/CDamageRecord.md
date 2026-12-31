> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDamageRecord"
navbar: dynamic
asidebar: hide
---
# CDamageRecord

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
| `m_PlayerDamager` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 48 (0x30) | - | - | - |
| `m_PlayerRecipient` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 52 (0x34) | - | - | - |
| `m_hPlayerControllerDamager` | [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController)? | 56 (0x38) | - | - | - |
| `m_hPlayerControllerRecipient` | [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController)? | 60 (0x3C) | - | - | - |
| `m_szPlayerDamagerName` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |
| `m_szPlayerRecipientName` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |
| `m_DamagerXuid` | [integer](/cs2/api_reference/lua/base#integer) | 80 (0x50) | - | - | - |
| `m_RecipientXuid` | [integer](/cs2/api_reference/lua/base#integer) | 88 (0x58) | - | - | - |
| `m_flBulletsDamage` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_flDamage` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_flActualHealthRemoved` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_iNumHits` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_iLastBulletUpdate` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_bIsOtherEnemy` | [boolean](/cs2/api_reference/lua/base#boolean) | 116 (0x74) | - | - | - |
| `m_killType` | [EKillTypes\_t](/cs2/dumped_data/schema/server/EKillTypes_t) | 117 (0x75) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController\_DamageServices](/cs2/dumped_data/schema/client/CCSPlayerController_DamageServices) | `m_DamageList` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CDamageRecord](/cs2/dumped_data/schema/server/CDamageRecord) | class | - |

