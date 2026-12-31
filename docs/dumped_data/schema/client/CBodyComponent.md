> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyComponent"
navbar: dynamic
asidebar: hide
---
# CBodyComponent

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `CEntityComponent`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 8 (0x08) | - | - | `MNotSaved` |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 72 (0x48) | - | - | `MNotSaved` |

## Inherited Fields From CEntityComponent

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_CBodyComponent` | client | - |
| [CBodyComponentPoint](/cs2/dumped_data/schema/client/CBodyComponentPoint) | - | client | class |
| [CBodyComponentSkeletonInstance](/cs2/dumped_data/schema/client/CBodyComponentSkeletonInstance) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBodyComponent](/cs2/dumped_data/schema/server/CBodyComponent) | class | - |
| Deadlock | client | [CBodyComponent](/deadlock/dumped_data/schema/client/CBodyComponent) | class | differs |

