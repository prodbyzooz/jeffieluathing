> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ValueRemapperMomentumType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ValueRemapperMomentumType\_t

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
| `MomentumType_None` | `0` | `0x00` | - |
| `MomentumType_Friction` | `1` | `0x01` | - |
| `MomentumType_SpringTowardSnapValue` | `2` | `0x02` | - |
| `MomentumType_SpringAwayFromSnapValue` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_nMomentumType` | client | - |
| [CPointValueRemapper](/cs2/dumped_data/schema/server/CPointValueRemapper) | `m_nMomentumType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ValueRemapperMomentumType\_t](/deadlock/dumped_data/schema/server/ValueRemapperMomentumType_t) | enum | identical |

