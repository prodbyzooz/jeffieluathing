> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ValueRemapperOutputType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ValueRemapperOutputType\_t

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
| `OutputType_AnimationCycle` | `0` | `0x00` | - |
| `OutputType_RotationX` | `1` | `0x01` | - |
| `OutputType_RotationY` | `2` | `0x02` | - |
| `OutputType_RotationZ` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_nOutputType` | client | - |
| [CPointValueRemapper](/cs2/dumped_data/schema/server/CPointValueRemapper) | `m_nOutputType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ValueRemapperOutputType\_t](/deadlock/dumped_data/schema/server/ValueRemapperOutputType_t) | enum | identical |

