> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "filter_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# filter\_t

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
| `FILTER_AND` | `0` | `0x00` | - |
| `FILTER_OR` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFilterMultiple](/cs2/dumped_data/schema/client/CFilterMultiple) | `m_nFilterType` | client | - |
| [CFilterMultiple](/cs2/dumped_data/schema/server/CFilterMultiple) | `m_nFilterType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [filter\_t](/deadlock/dumped_data/schema/server/filter_t) | enum | identical |

