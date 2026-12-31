> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointWorldTextJustifyHorizontal_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PointWorldTextJustifyHorizontal\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `POINT_WORLD_TEXT_JUSTIFY_HORIZONTAL_LEFT` | `0` | `0x00` | - |
| `POINT_WORLD_TEXT_JUSTIFY_HORIZONTAL_CENTER` | `1` | `0x01` | - |
| `POINT_WORLD_TEXT_JUSTIFY_HORIZONTAL_RIGHT` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointWorldText](/cs2/dumped_data/schema/client/C_PointWorldText) | `m_nJustifyHorizontal` | client | - |
| [CPointWorldText](/cs2/dumped_data/schema/server/CPointWorldText) | `m_nJustifyHorizontal` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointWorldTextJustifyHorizontal\_t](/deadlock/dumped_data/schema/server/PointWorldTextJustifyHorizontal_t) | enum | identical |

