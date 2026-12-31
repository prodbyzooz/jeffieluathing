> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_ItemServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_ItemServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CPlayer_ItemServices`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_ItemServices](/cs2/dumped_data/schema/client/CPlayer_ItemServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bHasDefuser` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | - |
| `m_bHasHelmet` | [boolean](/cs2/api_reference/lua/base#boolean) | 73 (0x49) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_ItemServices

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pItemServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_ItemServices](/cs2/dumped_data/schema/server/CCSPlayer_ItemServices) | class | - |

