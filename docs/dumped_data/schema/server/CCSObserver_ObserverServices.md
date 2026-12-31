> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSObserver_ObserverServices"
navbar: dynamic
asidebar: hide
---
# CCSObserver\_ObserverServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CPlayer_ObserverServices`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_ObserverServices](/cs2/dumped_data/schema/server/CPlayer_ObserverServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_ObserverServices

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iObserverMode` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_hObserverTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 76 (0x4C) | - | - | - |
| `m_iObserverLastMode` | [ObserverMode\_t](/cs2/dumped_data/schema/server/ObserverMode_t) | 80 (0x50) | - | - | - |
| `m_bForcedObserverMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSObserver\_ObserverServices](/cs2/dumped_data/schema/client/CCSObserver_ObserverServices) | class | - |

