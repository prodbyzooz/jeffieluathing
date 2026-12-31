> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SceneOnPlayerDeath_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SceneOnPlayerDeath\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SCENE_ONPLAYERDEATH_DO_NOTHING` | `0` | `0x00` | - |
| `SCENE_ONPLAYERDEATH_CANCEL` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSceneEntity](/cs2/dumped_data/schema/server/CSceneEntity) | `m_iPlayerDeathBehavior` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SceneOnPlayerDeath\_t](/deadlock/dumped_data/schema/server/SceneOnPlayerDeath_t) | enum | identical |

