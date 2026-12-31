> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncMover::Move_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CFuncMover::Move\_t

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
| `MOVE_LOOP` | `0` | `0x00` | `MPropertyFriendlyName`: "Loop" |
| `MOVE_OSCILLATE` | `1` | `0x01` | `MPropertyFriendlyName`: "Oscillate" |
| `MOVE_STOP_AT_END` | `2` | `0x02` | `MPropertyFriendlyName`: "Stop at End" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_eMoveType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CFuncMover::Move\_t](/deadlock/dumped_data/schema/server/CFuncMover::Move_t) | enum | identical |

