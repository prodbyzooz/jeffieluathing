> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyComponentPoint"
navbar: dynamic
asidebar: hide
---
# CBodyComponentPoint

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `432 (0x01B0)`
- Size bytes: `432`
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
| `m_sceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode) | 128 (0x80) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Inherited Fields From CBodyComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 8 (0x08) | - | - | `MNotSaved` |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 72 (0x48) | - | - | `MNotSaved` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBodyComponentPoint](/cs2/dumped_data/schema/server/CBodyComponentPoint) | class | - |
| Deadlock | client | [CBodyComponentPoint](/deadlock/dumped_data/schema/client/CBodyComponentPoint) | class | differs |

