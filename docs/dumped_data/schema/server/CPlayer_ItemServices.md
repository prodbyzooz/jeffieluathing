> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_ItemServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_ItemServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_pItemServices` | server | - |
| [CCSPlayer\_ItemServices](/cs2/dumped_data/schema/server/CCSPlayer_ItemServices) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPlayer\_ItemServices](/cs2/dumped_data/schema/client/CPlayer_ItemServices) | class | - |
| Deadlock | server | [CPlayer\_ItemServices](/deadlock/dumped_data/schema/server/CPlayer_ItemServices) | class | identical |

