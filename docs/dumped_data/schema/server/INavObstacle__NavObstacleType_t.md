> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "INavObstacle::NavObstacleType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# INavObstacle::NavObstacleType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NAV_OBSTACLE_TYPE_NONE` | `0` | `0x00` | - |
| `NAV_OBSTACLE_TYPE_AVOID` | `1` | `0x01` | - |
| `NAV_OBSTACLE_TYPE_CONN` | `2` | `0x02` | - |
| `NAV_OBSTACLE_TYPE_BLOCK` | `3` | `0x03` | - |
| `NAV_OBSTACLE_TYPE_PERMANENT_BLOCK` | `4` | `0x04` | - |
| `NAV_OBSTACLE_TYPE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysicsProp](/cs2/dumped_data/schema/server/CPhysicsProp) | `m_nNavObstacleType` | server | - |
| [CRagdollProp](/cs2/dumped_data/schema/server/CRagdollProp) | `m_nNavObstacleType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [INavObstacle::NavObstacleType\_t](/deadlock/dumped_data/schema/server/INavObstacle::NavObstacleType_t) | enum | identical |

