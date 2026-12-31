> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSMatchStats_t"
navbar: dynamic
asidebar: hide
---
# CSMatchStats\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `192 (0xC0)`
- Size bytes: `192`
- Parent: `CSPerRoundStats_t`
- Inherited fields: `13`
- Product: Counter-Strike 2

## Inheritance

- [CSPerRoundStats\_t](/cs2/dumped_data/schema/server/CSPerRoundStats_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iEnemy5Ks` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_iEnemy4Ks` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_iEnemy3Ks` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_iEnemyKnifeKills` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_iEnemyTaserKills` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_iEnemy2Ks` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_iUtility_Count` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_iUtility_Successes` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_iUtility_Enemies` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_iFlash_Count` | [number](/cs2/api_reference/lua/base#number) | 140 (0x8C) | - | - | - |
| `m_iFlash_Successes` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_flHealthPointsRemovedTotal` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_flHealthPointsDealtTotal` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_nShotsFiredTotal` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_nShotsOnTargetTotal` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_i1v1Count` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_i1v1Wins` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_i1v2Count` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_i1v2Wins` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_iEntryCount` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_iEntryWins` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |

## Inherited Fields From CSPerRoundStats\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iKills` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_iDeaths` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_iAssists` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_iDamage` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_iEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_iMoneySaved` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_iKillReward` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_iLiveTime` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_iHeadShotKills` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_iObjective` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_iCashEarned` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_iUtilityDamage` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_iEnemiesFlashed` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayerController_ActionTrackingServices) | `m_matchStats` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CSMatchStats\_t](/cs2/dumped_data/schema/client/CSMatchStats_t) | class | - |

