> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSAdditionalMatchStats_t"
navbar: dynamic
asidebar: hide
---
# CSAdditionalMatchStats\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `320 (0x0140)`
- Size bytes: `320`
- Parent: `CSAdditionalPerRoundStats_t`
- Inherited fields: `12`
- Product: Counter-Strike 2

## Inheritance

- [CSAdditionalPerRoundStats\_t](/cs2/dumped_data/schema/server/CSAdditionalPerRoundStats_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_numRoundsSurvivedStreak` | [number](/cs2/api_reference/lua/base#number) | 272 (0x0110) | - | - | - |
| `m_maxNumRoundsSurvivedStreak` | [number](/cs2/api_reference/lua/base#number) | 276 (0x0114) | - | - | - |
| `m_numRoundsSurvivedTotal` | [number](/cs2/api_reference/lua/base#number) | 280 (0x0118) | - | - | - |
| `m_iRoundsWonWithoutPurchase` | [number](/cs2/api_reference/lua/base#number) | 284 (0x011C) | - | - | - |
| `m_iRoundsWonWithoutPurchaseTotal` | [number](/cs2/api_reference/lua/base#number) | 288 (0x0120) | - | - | - |
| `m_numFirstKills` | [number](/cs2/api_reference/lua/base#number) | 292 (0x0124) | - | - | - |
| `m_numClutchKills` | [number](/cs2/api_reference/lua/base#number) | 296 (0x0128) | - | - | - |
| `m_numPistolKills` | [number](/cs2/api_reference/lua/base#number) | 300 (0x012C) | - | - | - |
| `m_numSniperKills` | [number](/cs2/api_reference/lua/base#number) | 304 (0x0130) | - | - | - |
| `m_iNumSuicides` | [number](/cs2/api_reference/lua/base#number) | 308 (0x0134) | - | - | - |
| `m_iNumTeamKills` | [number](/cs2/api_reference/lua/base#number) | 312 (0x0138) | - | - | - |
| `m_flTeamDamage` | [number](/cs2/api_reference/lua/base#number) | 316 (0x013C) | - | - | - |

## Inherited Fields From CSAdditionalPerRoundStats\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_numChickensKilled` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_killsWhileBlind` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_bombCarrierkills` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flBurnDamageInflicted` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flBlastDamageInflicted` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_iDinks` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_bFreshStartThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |
| `m_bBombPlantedAndAlive` | [boolean](/cs2/api_reference/lua/base#boolean) | 25 (0x19) | - | - | - |
| `m_nDefuseStarts` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nHostagePickUps` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_numTeammatesFlashed` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_strAnnotationsWorkshopId` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |

