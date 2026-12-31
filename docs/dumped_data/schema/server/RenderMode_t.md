> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# RenderMode\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `kRenderNormal` | `0` | `0x00` | - |
| `kRenderTransAlpha` | `1` | `0x01` | - |
| `kRenderNone` | `2` | `0x02` | - |
| `kRenderModeCount` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nRenderMode` | client | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nRenderMode` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [RenderMode\_t](/deadlock/dumped_data/schema/server/RenderMode_t) | enum | identical |

