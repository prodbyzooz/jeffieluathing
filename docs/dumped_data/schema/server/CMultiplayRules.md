> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMultiplayRules"
navbar: dynamic
asidebar: hide
---
# CMultiplayRules

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `CGameRules`
- Inherited fields: `8`
- Product: Counter-Strike 2

## Inheritance

- [CGameRules](/cs2/dumped_data/schema/server/CGameRules) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CGameRules

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_szQuestName` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `m_nQuestPhase` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_nLastMatchTime` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_nLastMatchTime_MatchID64` | [integer](/cs2/api_reference/lua/base#integer) | 184 (0xB8) | - | - | - |
| `m_nTotalPausedTicks` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_nPauseStartTick` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_bGamePaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 200 (0xC8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTeamplayRules](/cs2/dumped_data/schema/server/CTeamplayRules) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_MultiplayRules](/cs2/dumped_data/schema/client/C_MultiplayRules) | class | - |
| Deadlock | server | [CMultiplayRules](/deadlock/dumped_data/schema/server/CMultiplayRules) | class | identical |

