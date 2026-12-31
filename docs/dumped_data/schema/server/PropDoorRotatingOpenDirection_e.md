> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PropDoorRotatingOpenDirection_e"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PropDoorRotatingOpenDirection\_e

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DOOR_ROTATING_OPEN_BOTH_WAYS` | `0` | `0x00` | - |
| `DOOR_ROTATING_OPEN_FORWARD` | `1` | `0x01` | - |
| `DOOR_ROTATING_OPEN_BACKWARD` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPropDoorRotating](/cs2/dumped_data/schema/server/CPropDoorRotating) | `m_eOpenDirection` | server | - |
| [CPropDoorRotating](/cs2/dumped_data/schema/server/CPropDoorRotating) | `m_eCurrentOpenDirection` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PropDoorRotatingOpenDirection\_e](/deadlock/dumped_data/schema/server/PropDoorRotatingOpenDirection_e) | enum | identical |

