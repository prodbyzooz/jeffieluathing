> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ValueRemapperInputType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ValueRemapperInputType\_t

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
| `InputType_PlayerShootPosition` | `0` | `0x00` | - |
| `InputType_PlayerShootPositionAroundAxis` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_nInputType` | client | - |
| [CPointValueRemapper](/cs2/dumped_data/schema/server/CPointValueRemapper) | `m_nInputType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ValueRemapperInputType\_t](/deadlock/dumped_data/schema/server/ValueRemapperInputType_t) | enum | identical |

