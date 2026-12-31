> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyComponentBaseAnimGraph"
navbar: dynamic
asidebar: hide
---
# CBodyComponentBaseAnimGraph

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `2992 (0x0BB0)`
- Size bytes: `2992`
- Parent: `CBodyComponentSkeletonInstance`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CBodyComponentSkeletonInstance](/cs2/dumped_data/schema/client/CBodyComponentSkeletonInstance) (class)
- [CBodyComponent](/cs2/dumped_data/schema/client/CBodyComponent) (class)
- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_animationController` | [CBaseAnimGraphController](/cs2/dumped_data/schema/client/CBaseAnimGraphController) | 1296 (0x0510) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Inherited Fields From CBodyComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 8 (0x08) | - | - | `MNotSaved` |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 72 (0x48) | - | - | `MNotSaved` |

## Inherited Fields From CBodyComponentSkeletonInstance

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_skeletonInstance` | [CSkeletonInstance](/cs2/dumped_data/schema/client/CSkeletonInstance) | 128 (0x80) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBodyComponentBaseAnimGraph](/cs2/dumped_data/schema/server/CBodyComponentBaseAnimGraph) | class | - |
| Deadlock | client | [CBodyComponentBaseAnimGraph](/deadlock/dumped_data/schema/client/CBodyComponentBaseAnimGraph) | class | differs |

