> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyComponent"
navbar: dynamic
asidebar: hide
---
# CBodyComponent

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_pSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode)? | 8 (0x08) | - | - | `MNotSaved` |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 72 (0x48) | - | - | `MNotSaved` |

## Inherited Fields From CEntityComponent

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_CBodyComponent` | server | - |
| [CBodyComponentPoint](/cs2/dumped_data/schema/server/CBodyComponentPoint) | - | server | class |
| [CBodyComponentSkeletonInstance](/cs2/dumped_data/schema/server/CBodyComponentSkeletonInstance) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CBodyComponent](/cs2/dumped_data/schema/client/CBodyComponent) | class | - |
| Deadlock | server | [CBodyComponent](/deadlock/dumped_data/schema/server/CBodyComponent) | class | differs |

