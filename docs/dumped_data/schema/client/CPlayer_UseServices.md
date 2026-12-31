> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_UseServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_UseServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BasePlayerPawn](/cs2/dumped_data/schema/client/C_BasePlayerPawn) | `m_pUseServices` | client | - |
| [CCSObserver\_UseServices](/cs2/dumped_data/schema/client/CCSObserver_UseServices) | - | client | class |
| [CCSPlayer\_UseServices](/cs2/dumped_data/schema/client/CCSPlayer_UseServices) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CPlayer\_UseServices](/cs2/dumped_data/schema/server/CPlayer_UseServices) | class | - |
| Deadlock | client | [CPlayer\_UseServices](/deadlock/dumped_data/schema/client/CPlayer_UseServices) | class | identical |

