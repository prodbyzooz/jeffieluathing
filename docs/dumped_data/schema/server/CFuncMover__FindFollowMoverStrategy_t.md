> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncMover::FindFollowMoverStrategy_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CFuncMover::FindFollowMoverStrategy\_t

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
| `FIND_FOLLOW_MOVER_FORWARD_CLOSEST` | `0` | `0x00` | - |
| `FIND_FOLLOW_MOVER_REVERSE_CLOSEST` | `1` | `0x01` | - |
| `FIND_FOLLOW_MOVER_BIDIRECTIONAL_CLOSEST` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_eFindFollowMoverStrategy` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CFuncMover::FindFollowMoverStrategy\_t](/deadlock/dumped_data/schema/server/CFuncMover::FindFollowMoverStrategy_t) | enum | identical |

