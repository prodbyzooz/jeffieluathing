> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PerformanceMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PerformanceMode\_t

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
| `PM_NORMAL` | `0` | `0x00` | - |
| `PM_NO_GIBS` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BreakableProp](/cs2/dumped_data/schema/client/C_BreakableProp) | `m_PerformanceMode` | client | - |
| [CBreakable](/cs2/dumped_data/schema/server/CBreakable) | `m_PerformanceMode` | server | - |
| [CBreakableProp](/cs2/dumped_data/schema/server/CBreakableProp) | `m_PerformanceMode` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PerformanceMode\_t](/deadlock/dumped_data/schema/server/PerformanceMode_t) | enum | identical |

