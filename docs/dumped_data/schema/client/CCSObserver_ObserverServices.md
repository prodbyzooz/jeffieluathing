> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSObserver_ObserverServices"
navbar: dynamic
asidebar: hide
---
# CCSObserver\_ObserverServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `CPlayer_ObserverServices`
- Inherited fields: `8`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_ObserverServices](/cs2/dumped_data/schema/client/CPlayer_ObserverServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_obsInterpState` | [ObserverInterpState\_t](/cs2/dumped_data/schema/server/ObserverInterpState_t) | 112 (0x70) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_ObserverServices

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iObserverMode` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_hObserverTarget` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 76 (0x4C) | - | - | - |
| `m_iObserverLastMode` | [ObserverMode\_t](/cs2/dumped_data/schema/server/ObserverMode_t) | 80 (0x50) | - | - | - |
| `m_bForcedObserverMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |
| `m_flObserverChaseDistance` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | `MNotSaved` |
| `m_flObserverChaseDistanceCalcTime` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSObserverPawn](/cs2/dumped_data/schema/client/C_CSObserverPawn) | `m_pObserverServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSObserver\_ObserverServices](/cs2/dumped_data/schema/server/CCSObserver_ObserverServices) | class | - |

