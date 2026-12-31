> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseCursorWakePriority_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseCursorWakePriority\_t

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
| `WakeElegantly` | `0` | `0x00` | `MPropertyFriendlyName`: "Proceed Elegantly."<br />`MPropertyDescription`: "Request elegant wind-down of any associated work (e.g. vcd interrupt), then proceed afterwards." |
| `WakeImmediate` | `1` | `0x01` | `MPropertyFriendlyName`: "Proceed Immediately."<br />`MPropertyDescription`: "Stop the node action without any wind-down, then proceed afterwards." |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseCursorWakePriority\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseCursorWakePriority_t) | enum | identical |

