> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FuncRotatorRotationSummaryFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# FuncRotatorRotationSummaryFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 64

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eNone` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `eRotateBegin` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `eEventsDispatched` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `eRotateCompleted` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `eOscillateStart` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `eOscillateEnd` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `eOscillateArrived` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `eOscillateDepart` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FuncRotatorRotationSummary\_t](/cs2/dumped_data/schema/server/FuncRotatorRotationSummary_t) | `nFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [FuncRotatorRotationSummaryFlags\_t](/deadlock/dumped_data/schema/server/FuncRotatorRotationSummaryFlags_t) | enum | identical |

