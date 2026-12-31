> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSPerRoundStats_t"
navbar: dynamic
asidebar: hide
---
# CSPerRoundStats\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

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
| [CCSPlayerController\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayerController_ActionTrackingServices) | `m_perRoundStats` | server | - |
| [CSMatchStats\_t](/cs2/dumped_data/schema/server/CSMatchStats_t) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CSPerRoundStats\_t](/cs2/dumped_data/schema/client/CSPerRoundStats_t) | class | - |

