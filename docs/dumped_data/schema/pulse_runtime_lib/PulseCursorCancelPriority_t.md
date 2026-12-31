> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseCursorCancelPriority_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseCursorCancelPriority\_t

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | `MPropertyFriendlyName`: "Keep running normally." |
| `CancelOnSucceeded` | `1` | `0x01` | `MPropertyFriendlyName`: "Kill After."<br />`MPropertyDescription`: "Do not stop the current yielding node, but do not continue to the next node afterwards." |
| `SoftCancel` | `2` | `0x02` | `MPropertyFriendlyName`: "Kill Elegantly."<br />`MPropertyDescription`: "Request elegant wind-down of any associated work (e.g. vcd interrupt)." |
| `HardCancel` | `3` | `0x03` | `MPropertyFriendlyName`: "Kill Immediately."<br />`MPropertyDescription`: "Stop without any wind-down." |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_WaitForCursorsWithTag](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTag) | `m_nDesiredKillPriority` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseCursorCancelPriority\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseCursorCancelPriority_t) | enum | identical |

