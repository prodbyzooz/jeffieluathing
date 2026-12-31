> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MoveCollide_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# MoveCollide\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MOVECOLLIDE_DEFAULT` | `0` | `0x00` | - |
| `MOVECOLLIDE_FLY_BOUNCE` | `1` | `0x01` | - |
| `MOVECOLLIDE_FLY_CUSTOM` | `2` | `0x02` | - |
| `MOVECOLLIDE_FLY_SLIDE` | `3` | `0x03` | - |
| `MOVECOLLIDE_MAX_BITS` | `3` | `0x03` | - |
| `MOVECOLLIDE_COUNT` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_MoveCollide` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_MoveCollide` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [MoveCollide\_t](/deadlock/dumped_data/schema/server/MoveCollide_t) | enum | identical |

