> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DoorState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DoorState\_t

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
| `DOOR_STATE_CLOSED` | `0` | `0x00` | - |
| `DOOR_STATE_OPENING` | `1` | `0x01` | - |
| `DOOR_STATE_OPEN` | `2` | `0x02` | - |
| `DOOR_STATE_CLOSING` | `3` | `0x03` | - |
| `DOOR_STATE_AJAR` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BasePropDoor](/cs2/dumped_data/schema/client/C_BasePropDoor) | `m_eDoorState` | client | - |
| [CBasePropDoor](/cs2/dumped_data/schema/server/CBasePropDoor) | `m_eDoorState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DoorState\_t](/deadlock/dumped_data/schema/server/DoorState_t) | enum | identical |

