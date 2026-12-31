> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "Disposition_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# Disposition\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `D_ER` | `0` | `0x00` | - |
| `D_ERROR` | `0` | `0x00` | - |
| `D_HT` | `1` | `0x01` | - |
| `D_HATE` | `1` | `0x01` | - |
| `D_FR` | `2` | `0x02` | - |
| `D_FEAR` | `2` | `0x02` | - |
| `D_LI` | `3` | `0x03` | - |
| `D_LIKE` | `3` | `0x03` | - |
| `D_NU` | `4` | `0x04` | - |
| `D_NEUTRAL` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [Relationship\_t](/cs2/dumped_data/schema/server/Relationship_t) | `disposition` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [Disposition\_t](/deadlock/dumped_data/schema/server/Disposition_t) | enum | identical |

