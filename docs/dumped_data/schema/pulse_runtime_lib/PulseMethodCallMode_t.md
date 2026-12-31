> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseMethodCallMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseMethodCallMode\_t

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SYNC_WAIT_FOR_COMPLETION` | `0` | `0x00` | `MPropertyFriendlyName`: "Wait For Completion"<br />`MPropertyDescription`: "Synchronous - Wait for this node to fully complete before proceeding." |
| `ASYNC_FIRE_AND_FORGET` | `1` | `0x01` | `MPropertyFriendlyName`: "Proceed Immediately"<br />`MPropertyDescription`: "Asynchronous - This node executes independently using a new Cursor. Formerly 'Fire and Forget'. Equivalent to scheduling using an additional 'Fire Child Cursors' node." |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Step\_CallExternalMethod](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Step_CallExternalMethod) | `m_nAsyncCallMode` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseMethodCallMode\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseMethodCallMode_t) | enum | identical |

