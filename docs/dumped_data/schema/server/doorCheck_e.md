> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "doorCheck_e"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# doorCheck\_e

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
| `DOOR_CHECK_FORWARD` | `0` | `0x00` | - |
| `DOOR_CHECK_BACKWARD` | `1` | `0x01` | - |
| `DOOR_CHECK_FULL` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPropDoorRotating](/cs2/dumped_data/schema/server/CPropDoorRotating) | `m_eDefaultCheckDirection` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [doorCheck\_e](/deadlock/dumped_data/schema/server/doorCheck_e) | enum | identical |

