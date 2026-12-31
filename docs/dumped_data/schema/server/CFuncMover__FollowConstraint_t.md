> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncMover::FollowConstraint_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CFuncMover::FollowConstraint\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FOLLOW_CONSTRAINT_DISTANCE` | `0` | `0x00` | - |
| `FOLLOW_CONSTRAINT_SPRING` | `1` | `0x01` | - |
| `FOLLOW_CONSTRAINT_RATIO` | `2` | `0x02` | - |
| `FOLLOW_CONSTRAINT_COUPLER` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_eFollowConstraint` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CFuncMover::FollowConstraint\_t](/deadlock/dumped_data/schema/server/CFuncMover::FollowConstraint_t) | enum | identical |

