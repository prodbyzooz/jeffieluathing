> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BreakableContentsType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BreakableContentsType\_t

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
| `BC_DEFAULT` | `0` | `0x00` | - |
| `BC_EMPTY` | `1` | `0x01` | - |
| `BC_PROP_GROUP_OVERRIDE` | `2` | `0x02` | - |
| `BC_PARTICLE_SYSTEM_OVERRIDE` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BreakableProp](/cs2/dumped_data/schema/client/C_BreakableProp) | `m_BreakableContentsType` | client | - |
| [CBreakableProp](/cs2/dumped_data/schema/server/CBreakableProp) | `m_BreakableContentsType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [BreakableContentsType\_t](/deadlock/dumped_data/schema/server/BreakableContentsType_t) | enum | identical |

