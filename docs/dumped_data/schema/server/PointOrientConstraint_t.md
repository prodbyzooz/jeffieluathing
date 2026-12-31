> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointOrientConstraint_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PointOrientConstraint\_t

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
| `eNone` | `0` | `0x00` | - |
| `ePreserveUpAxis` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPointOrient](/cs2/dumped_data/schema/client/CPointOrient) | `m_nConstraint` | client | - |
| [CPointOrient](/cs2/dumped_data/schema/server/CPointOrient) | `m_nConstraint` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointOrientConstraint\_t](/deadlock/dumped_data/schema/server/PointOrientConstraint_t) | enum | identical |

