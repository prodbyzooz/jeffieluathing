> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncMover::OrientationUpdate_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CFuncMover::OrientationUpdate\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ORIENTATION_FORWARD_PATH` | `0` | `0x00` | - |
| `ORIENTATION_FORWARD_PATH_AND_FIXED_PITCH` | `1` | `0x01` | - |
| `ORIENTATION_FORWARD_PATH_AND_UP_CONTROL_POINT` | `2` | `0x02` | - |
| `ORIENTATION_MATCH_CONTROL_POINT` | `3` | `0x03` | - |
| `ORIENTATION_FIXED` | `4` | `0x04` | - |
| `ORIENTATION_FACE_PLAYER` | `5` | `0x05` | - |
| `ORIENTATION_FORWARD_MOVEMENT_DIRECTION` | `6` | `0x06` | - |
| `ORIENTATION_FORWARD_MOVEMENT_DIRECTION_AND_UP_CONTROL_POINT` | `7` | `0x07` | - |
| `ORIENTATION_FACE_ENTITY` | `8` | `0x08` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_eOrientationUpdate` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CFuncMover::OrientationUpdate\_t](/deadlock/dumped_data/schema/server/CFuncMover::OrientationUpdate_t) | enum | identical |

