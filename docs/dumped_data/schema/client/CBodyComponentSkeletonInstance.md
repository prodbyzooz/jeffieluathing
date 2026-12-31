> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyComponentSkeletonInstance"
navbar: dynamic
asidebar: hide
---
# CBodyComponentSkeletonInstance

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1296 (0x0510)`
- Size bytes: `1296`
- Parent: `CBodyComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CBodyComponent](/cs2/dumped_data/schema/client/CBodyComponent) (class)
- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_skeletonInstance` | [CSkeletonInstance](/cs2/dumped_data/schema/client/CSkeletonInstance) | 128 (0x80) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Inherited Fields From CBodyComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 8 (0x08) | - | - | `MNotSaved` |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 72 (0x48) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyComponentBaseAnimGraph](/cs2/dumped_data/schema/client/CBodyComponentBaseAnimGraph) | - | client | class |
| [CBodyComponentBaseModelEntity](/cs2/dumped_data/schema/client/CBodyComponentBaseModelEntity) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBodyComponentSkeletonInstance](/cs2/dumped_data/schema/server/CBodyComponentSkeletonInstance) | class | - |
| Deadlock | client | [CBodyComponentSkeletonInstance](/deadlock/dumped_data/schema/client/CBodyComponentSkeletonInstance) | class | differs |

