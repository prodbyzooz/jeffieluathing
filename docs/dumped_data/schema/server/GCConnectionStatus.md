> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "GCConnectionStatus"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# GCConnectionStatus

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `GCConnectionStatus_HAVE_SESSION` | `0` | `0x00` | - |
| `GCConnectionStatus_GC_GOING_DOWN` | `1` | `0x01` | - |
| `GCConnectionStatus_NO_SESSION` | `2` | `0x02` | - |
| `GCConnectionStatus_NO_SESSION_IN_LOGON_QUEUE` | `3` | `0x03` | - |
| `GCConnectionStatus_NO_STEAM` | `4` | `0x04` | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [GCConnectionStatus](/deadlock/dumped_data/schema/server/GCConnectionStatus) | enum | differs |

