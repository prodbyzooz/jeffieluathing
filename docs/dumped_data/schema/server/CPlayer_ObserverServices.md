> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_ObserverServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_ObserverServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `88 (0x58)`
- Size bytes: `88`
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
| `m_hObserverTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 76 (0x4C) | - | - | - |
| `m_iObserverLastMode` | [ObserverMode\_t](/cs2/dumped_data/schema/server/ObserverMode_t) | 80 (0x50) | - | - | - |
| `m_bForcedObserverMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_pObserverServices` | server | - |
| [CCSObserver\_ObserverServices](/cs2/dumped_data/schema/server/CCSObserver_ObserverServices) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPlayer\_ObserverServices](/cs2/dumped_data/schema/client/CPlayer_ObserverServices) | class | - |
| Deadlock | server | [CPlayer\_ObserverServices](/deadlock/dumped_data/schema/server/CPlayer_ObserverServices) | class | differs |

