> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointWorldTextReorientMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PointWorldTextReorientMode\_t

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
| `POINT_WORLD_TEXT_REORIENT_NONE` | `0` | `0x00` | - |
| `POINT_WORLD_TEXT_REORIENT_AROUND_UP` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointWorldText](/cs2/dumped_data/schema/client/C_PointWorldText) | `m_nReorientMode` | client | - |
| [CPointWorldText](/cs2/dumped_data/schema/server/CPointWorldText) | `m_nReorientMode` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointWorldTextReorientMode\_t](/deadlock/dumped_data/schema/server/PointWorldTextReorientMode_t) | enum | identical |

