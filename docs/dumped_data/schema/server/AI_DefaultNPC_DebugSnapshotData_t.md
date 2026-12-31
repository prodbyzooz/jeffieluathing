> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_DefaultNPC_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_DefaultNPC\_DebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `DebugSnapshotBaseStructuredData_t`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Default NPC"

## Inheritance

- [DebugSnapshotBaseStructuredData\_t](/cs2/dumped_data/schema/server/DebugSnapshotBaseStructuredData_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `s_npc_current_ability` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `s_npc_current_held_ability` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `s_npc_tactic_current` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `s_npc_tactic_phase` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `tactic_interrupt_conditions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 40 (0x28) | - | - | - |
| `path_query` | [AI\_DefaultNPC\_DebugSnapshotData\_t.PathQuery\_t](/cs2/dumped_data/schema/server/AI_DefaultNPC_DebugSnapshotData_t::PathQuery_t) | 64 (0x40) | - | - | - |
| `path_queries_speculative` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AI\_DefaultNPC\_DebugSnapshotData\_t.PathQuery\_t](/cs2/dumped_data/schema/server/AI_DefaultNPC_DebugSnapshotData_t::PathQuery_t)&gt; | 104 (0x68) | - | - | - |

## Inherited Fields From DebugSnapshotBaseStructuredData\_t

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_DefaultNPC\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_DefaultNPC_DebugSnapshotData_t) | class | differs |

