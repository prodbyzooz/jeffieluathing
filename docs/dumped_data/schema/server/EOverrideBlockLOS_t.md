> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EOverrideBlockLOS_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EOverrideBlockLOS\_t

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
| `BLOCK_LOS_DEFAULT` | `0` | `0x00` | - |
| `BLOCK_LOS_FORCE_FALSE` | `1` | `0x01` | - |
| `BLOCK_LOS_FORCE_TRUE` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBreakable](/cs2/dumped_data/schema/server/CBreakable) | `m_nOverrideBlockLOS` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EOverrideBlockLOS\_t](/deadlock/dumped_data/schema/server/EOverrideBlockLOS_t) | enum | identical |

