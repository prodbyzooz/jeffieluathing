> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointTemplateOwnerSpawnGroupType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PointTemplateOwnerSpawnGroupType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `INSERT_INTO_POINT_TEMPLATE_SPAWN_GROUP` | `0` | `0x00` | - |
| `INSERT_INTO_CURRENTLY_ACTIVE_SPAWN_GROUP` | `1` | `0x01` | - |
| `INSERT_INTO_NEWLY_CREATED_SPAWN_GROUP` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPointTemplate](/cs2/dumped_data/schema/client/CPointTemplate) | `m_ownerSpawnGroupType` | client | - |
| [CPointTemplate](/cs2/dumped_data/schema/server/CPointTemplate) | `m_ownerSpawnGroupType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointTemplateOwnerSpawnGroupType\_t](/deadlock/dumped_data/schema/server/PointTemplateOwnerSpawnGroupType_t) | enum | identical |

