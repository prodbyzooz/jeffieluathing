> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_HostageServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_HostageServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hCarriedHostage` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 72 (0x48) | - | - | - |
| `m_hCarriedHostageProp` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 76 (0x4C) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pHostageServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_HostageServices](/cs2/dumped_data/schema/server/CCSPlayer_HostageServices) | class | - |

