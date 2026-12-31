> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FuncMoverMovementSummaryFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# FuncMoverMovementSummaryFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 256

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eNone` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `eMovementBegin` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `eStopBegin` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `eStopComplete` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `eReversing` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `eEventsDispatched` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `eLoopToStart` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `eLoopToEnd` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `eTransitionComplete` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `eStoppedDuringTransition` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FuncMoverMovementSummary\_t](/cs2/dumped_data/schema/server/FuncMoverMovementSummary_t) | `nFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [FuncMoverMovementSummaryFlags\_t](/deadlock/dumped_data/schema/server/FuncMoverMovementSummaryFlags_t) | enum | identical |

