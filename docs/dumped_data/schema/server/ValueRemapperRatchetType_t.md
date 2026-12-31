> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ValueRemapperRatchetType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ValueRemapperRatchetType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `RatchetType_Absolute` | `0` | `0x00` | - |
| `RatchetType_EachEngage` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_nRatchetType` | client | - |
| [CPointValueRemapper](/cs2/dumped_data/schema/server/CPointValueRemapper) | `m_nRatchetType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ValueRemapperRatchetType\_t](/deadlock/dumped_data/schema/server/ValueRemapperRatchetType_t) | enum | identical |

