> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_ActionTrackingServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_ActionTrackingServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `896 (0x0380)`
- Size bytes: `896`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hLastWeaponBeforeC4AutoSwitch` | [value.View](/cs2/api_reference/engine/value#valueview) | 504 (0x01F8) | - | - | - |
| `m_bIsRescuing` | [boolean](/cs2/api_reference/lua/base#boolean) | 548 (0x0224) | - | - | - |
| `m_weaponPurchasesThisMatch` | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/server/WeaponPurchaseTracker_t) | 552 (0x0228) | - | - | - |
| `m_weaponPurchasesThisRound` | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/server/WeaponPurchaseTracker_t) | 664 (0x0298) | - | - | - |
| `m_weaponCarryOverIntoThisRound` | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/server/WeaponPurchaseTracker_t) | 776 (0x0308) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_pActionTrackingServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayer_ActionTrackingServices) | class | - |

