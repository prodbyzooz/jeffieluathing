> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ShatterGlassEntityPoolState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ShatterGlassEntityPoolState\_t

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
| `ENTITY_POOL_STATE_INVALID` | `0` | `0x00` | - |
| `ENTITY_POOL_STATE_AVAILABLE` | `1` | `0x01` | - |
| `ENTITY_POOL_STATE_IN_USE` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CShatterGlassShardPhysics](/cs2/dumped_data/schema/server/CShatterGlassShardPhysics) | `m_nPoolState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ShatterGlassEntityPoolState\_t](/deadlock/dumped_data/schema/server/ShatterGlassEntityPoolState_t) | enum | identical |

