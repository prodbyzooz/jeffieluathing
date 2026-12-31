> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ShardSolid_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ShardSolid\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SHARD_SOLID` | `0` | `0x00` | - |
| `SHARD_DEBRIS` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [shard\_model\_desc\_t](/cs2/dumped_data/schema/client/shard_model_desc_t) | `m_solid` | client | - |
| [shard\_model\_desc\_t](/cs2/dumped_data/schema/server/shard_model_desc_t) | `m_solid` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ShardSolid\_t](/deadlock/dumped_data/schema/server/ShardSolid_t) | enum | identical |

