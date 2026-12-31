> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityPlatformTypes_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EntityPlatformTypes\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ENTITY_NOT_PLATFORM` | `0` | `0x00` | - |
| `ENTITY_PLATFORM_PLAYER_FOLLOWS_YAW` | `1` | `0x01` | - |
| `ENTITY_PLATFORM_PLAYER_IGNORES_YAW` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_nPlatformType` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_nPlatformType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EntityPlatformTypes\_t](/deadlock/dumped_data/schema/server/EntityPlatformTypes_t) | enum | identical |

