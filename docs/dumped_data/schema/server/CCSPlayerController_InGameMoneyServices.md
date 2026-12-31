> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_InGameMoneyServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_InGameMoneyServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bReceivesMoneyNextRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_iMoneyEarnedForNextRound` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_iAccount` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_iStartAccount` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_iTotalCashSpent` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_iCashSpentThisRound` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | `m_pInGameMoneyServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerController\_InGameMoneyServices](/cs2/dumped_data/schema/client/CCSPlayerController_InGameMoneyServices) | class | - |

