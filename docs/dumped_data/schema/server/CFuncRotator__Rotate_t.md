> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncRotator::Rotate_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CFuncRotator::Rotate\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ROTATE_LOOP` | `0` | `0x00` | - |
| `ROTATE_OSCILLATE` | `1` | `0x01` | - |
| `ROTATE_STOP_AT_END` | `2` | `0x02` | - |
| `ROTATE_LOOK_AT_TARGET` | `3` | `0x03` | - |
| `ROTATE_LOOK_AT_TARGET_ONLY_YAW` | `4` | `0x04` | - |
| `ROTATE_LOOK_AT_TARGET_ONLY_PITCH` | `5` | `0x05` | - |
| `ROTATE_RETURN_TO_INITIAL_ORIENTATION` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncRotator](/cs2/dumped_data/schema/server/CFuncRotator) | `m_eRotateType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CFuncRotator::Rotate\_t](/deadlock/dumped_data/schema/server/CFuncRotator::Rotate_t) | enum | identical |

