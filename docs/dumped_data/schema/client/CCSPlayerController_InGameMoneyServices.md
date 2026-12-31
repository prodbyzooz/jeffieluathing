> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_InGameMoneyServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_InGameMoneyServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iAccount` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_iStartAccount` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_iTotalCashSpent` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_iCashSpentThisRound` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController) | `m_pInGameMoneyServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayerController\_InGameMoneyServices](/cs2/dumped_data/schema/server/CCSPlayerController_InGameMoneyServices) | class | - |

