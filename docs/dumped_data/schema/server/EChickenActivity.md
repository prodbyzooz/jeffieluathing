> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EChickenActivity"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EChickenActivity

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 12

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Idle` | `0` | `0x00` | - |
| `Squat` | `1` | `0x01` | - |
| `Walk` | `2` | `0x02` | - |
| `Run` | `3` | `0x03` | - |
| `Glide` | `4` | `0x04` | - |
| `Land` | `5` | `0x05` | - |
| `Panic` | `6` | `0x06` | - |
| `Trick` | `7` | `0x07` | - |
| `TurnInPlace` | `8` | `0x08` | - |
| `Feed` | `9` | `0x09` | - |
| `Sleep` | `10` | `0x0A` | - |
| `Shoulder` | `11` | `0x0B` | - |
| `LowOnFood` | `12` | `0x0C` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_desiredActivity` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_currentActivity` | server | - |

