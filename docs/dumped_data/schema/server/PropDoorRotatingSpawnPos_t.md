> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PropDoorRotatingSpawnPos_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PropDoorRotatingSpawnPos\_t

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
| `DOOR_SPAWN_CLOSED` | `0` | `0x00` | - |
| `DOOR_SPAWN_OPEN_FORWARD` | `1` | `0x01` | - |
| `DOOR_SPAWN_OPEN_BACK` | `2` | `0x02` | - |
| `DOOR_SPAWN_AJAR` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPropDoorRotating](/cs2/dumped_data/schema/server/CPropDoorRotating) | `m_eSpawnPosition` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PropDoorRotatingSpawnPos\_t](/deadlock/dumped_data/schema/server/PropDoorRotatingSpawnPos_t) | enum | identical |

