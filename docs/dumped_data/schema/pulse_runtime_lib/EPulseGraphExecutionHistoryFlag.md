> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EPulseGraphExecutionHistoryFlag"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EPulseGraphExecutionHistoryFlag

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 128

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NO_FLAGS` | `0` | `0x00` | `Value`: 0<br />`MPropertySuppressEnumerator`<br />`MEnumeratorIsNotAFlag` |
| `CURSOR_ADD_TAG` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `CURSOR_REMOVE_TAG` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `CURSOR_RETIRED` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `CURSOR_CREATE_CHILD` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `REQUIREMENT_PASS` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `REQUIREMENT_FAIL` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `CALL_TO_PULSE` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `RETURN` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [EPulseGraphExecutionHistoryFlag](/deadlock/dumped_data/schema/pulse_runtime_lib/EPulseGraphExecutionHistoryFlag) | enum | identical |

