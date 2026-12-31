> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_DefaultNPC_DebugSnapshotData_t::PathQuery_t"
navbar: dynamic
asidebar: hide
---
# AI\_DefaultNPC\_DebugSnapshotData\_t::PathQuery\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MDebugSnapshotDataSummaryFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInitialMovementId` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nCurrentMovementId` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nMode` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nType` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_nState` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_DefaultNPC\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_DefaultNPC_DebugSnapshotData_t) | `path_query` | server | - |
| [AI\_DefaultNPC\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_DefaultNPC_DebugSnapshotData_t) | `path_queries_speculative` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_DefaultNPC\_DebugSnapshotData\_t::PathQuery\_t](/deadlock/dumped_data/schema/server/AI_DefaultNPC_DebugSnapshotData_t::PathQuery_t) | class | differs |

