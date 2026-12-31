> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TOGGLE_STATE"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TOGGLE\_STATE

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
| `TS_AT_TOP` | `0` | `0x00` | - |
| `DOOR_OPEN` | `0` | `0x00` | - |
| `TS_AT_BOTTOM` | `1` | `0x01` | - |
| `DOOR_CLOSED` | `1` | `0x01` | - |
| `TS_GOING_UP` | `2` | `0x02` | - |
| `DOOR_OPENING` | `2` | `0x02` | - |
| `TS_GOING_DOWN` | `3` | `0x03` | - |
| `DOOR_CLOSING` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseToggle](/cs2/dumped_data/schema/server/CBaseToggle) | `m_toggle_state` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TOGGLE\_STATE](/deadlock/dumped_data/schema/server/TOGGLE_STATE) | enum | identical |

