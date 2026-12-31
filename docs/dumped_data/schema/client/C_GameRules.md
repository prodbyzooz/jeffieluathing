> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_GameRules"
navbar: dynamic
asidebar: hide
---
# C\_GameRules

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_nTotalPausedTicks` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nPauseStartTick` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_bGamePaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_MultiplayRules](/cs2/dumped_data/schema/client/C_MultiplayRules) | - | client | class |
| [C\_SingleplayRules](/cs2/dumped_data/schema/client/C_SingleplayRules) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CGameRules](/cs2/dumped_data/schema/server/CGameRules) | class | - |
| Deadlock | client | [C\_GameRules](/deadlock/dumped_data/schema/client/C_GameRules) | class | differs |

