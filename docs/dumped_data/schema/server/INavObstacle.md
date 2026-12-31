> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "INavObstacle"
navbar: dynamic
asidebar: hide
---
# INavObstacle

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nId` | [integer](/cs2/api_reference/lua/base#integer) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysicsProp](/cs2/dumped_data/schema/server/CPhysicsProp) | `m_nNavObstacleType` | server | - |
| [CRagdollProp](/cs2/dumped_data/schema/server/CRagdollProp) | `m_nNavObstacleType` | server | - |
| [CRagdollProp](/cs2/dumped_data/schema/server/CRagdollProp) | `m_vecNavObstacles` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [INavObstacle](/deadlock/dumped_data/schema/server/INavObstacle) | class | differs |

