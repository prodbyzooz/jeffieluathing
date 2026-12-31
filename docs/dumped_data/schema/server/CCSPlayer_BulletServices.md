> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_BulletServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_BulletServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_totalHitsOnServer` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_pBulletServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_BulletServices](/cs2/dumped_data/schema/client/CCSPlayer_BulletServices) | class | - |

