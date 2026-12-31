> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BloodType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BloodType

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ColorRed` | `0` | `0x00` | - |
| `ColorYellow` | `1` | `0x01` | - |
| `ColorGreen` | `2` | `0x02` | - |
| `ColorRedLVL2` | `3` | `0x03` | - |
| `ColorRedLVL3` | `4` | `0x04` | - |
| `ColorRedLVL4` | `5` | `0x05` | - |
| `ColorRedLVL5` | `6` | `0x06` | - |
| `ColorRedLVL6` | `7` | `0x07` | - |
| `None` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_nBloodType` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_nBloodType` | server | - |
| [CBlood](/cs2/dumped_data/schema/server/CBlood) | `m_Color` | server | - |

