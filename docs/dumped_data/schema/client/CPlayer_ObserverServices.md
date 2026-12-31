> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_ObserverServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_ObserverServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iObserverMode` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_hObserverTarget` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 76 (0x4C) | - | - | - |
| `m_iObserverLastMode` | [ObserverMode\_t](/cs2/dumped_data/schema/server/ObserverMode_t) | 80 (0x50) | - | - | - |
| `m_bForcedObserverMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |
| `m_flObserverChaseDistance` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | `MNotSaved` |
| `m_flObserverChaseDistanceCalcTime` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | `MNotSaved` |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BasePlayerPawn](/cs2/dumped_data/schema/client/C_BasePlayerPawn) | `m_pObserverServices` | client | - |
| [CCSObserver\_ObserverServices](/cs2/dumped_data/schema/client/CCSObserver_ObserverServices) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CPlayer\_ObserverServices](/cs2/dumped_data/schema/server/CPlayer_ObserverServices) | class | - |
| Deadlock | client | [CPlayer\_ObserverServices](/deadlock/dumped_data/schema/client/CPlayer_ObserverServices) | class | differs |

