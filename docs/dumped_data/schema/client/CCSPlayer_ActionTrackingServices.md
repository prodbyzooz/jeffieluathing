> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_ActionTrackingServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_ActionTrackingServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `416 (0x01A0)`
- Size bytes: `416`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hLastWeaponBeforeC4AutoSwitch` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 72 (0x48) | - | - | - |
| `m_bIsRescuing` | [boolean](/cs2/api_reference/lua/base#boolean) | 76 (0x4C) | - | - | - |
| `m_weaponPurchasesThisMatch` | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/client/WeaponPurchaseTracker_t) | 80 (0x50) | - | - | - |
| `m_weaponPurchasesThisRound` | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/client/WeaponPurchaseTracker_t) | 192 (0xC0) | - | - | - |
| `m_weaponCarryOverIntoThisRound` | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/client/WeaponPurchaseTracker_t) | 304 (0x0130) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pActionTrackingServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayer_ActionTrackingServices) | class | - |

