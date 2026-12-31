> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyComponentSkeletonInstance"
navbar: dynamic
asidebar: hide
---
# CBodyComponentSkeletonInstance

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1248 (0x04E0)`
- Size bytes: `1248`
- Parent: `CBodyComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CBodyComponent](/cs2/dumped_data/schema/server/CBodyComponent) (class)
- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_skeletonInstance` | [CSkeletonInstance](/cs2/dumped_data/schema/server/CSkeletonInstance) | 128 (0x80) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Inherited Fields From CBodyComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode)? | 8 (0x08) | - | - | `MNotSaved` |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 72 (0x48) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyComponentBaseAnimGraph](/cs2/dumped_data/schema/server/CBodyComponentBaseAnimGraph) | - | server | class |
| [CBodyComponentBaseModelEntity](/cs2/dumped_data/schema/server/CBodyComponentBaseModelEntity) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CBodyComponentSkeletonInstance](/cs2/dumped_data/schema/client/CBodyComponentSkeletonInstance) | class | - |
| Deadlock | server | [CBodyComponentSkeletonInstance](/deadlock/dumped_data/schema/server/CBodyComponentSkeletonInstance) | class | differs |

