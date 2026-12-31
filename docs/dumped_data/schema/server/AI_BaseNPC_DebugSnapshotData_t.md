> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_BaseNPC_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_BaseNPC\_DebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `392 (0x0188)`
- Size bytes: `392`
- Parent: `DebugSnapshotBaseStructuredData_t`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Base NPC"

## Inheritance

- [DebugSnapshotBaseStructuredData\_t](/cs2/dumped_data/schema/server/DebugSnapshotBaseStructuredData_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `npc_state` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `current_enemy` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `s_current_schedule` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `s_current_task` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `s_prev_schedule` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `s_npc_current_movement` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `s_last_task_end_location` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `conditions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 64 (0x40) | - | - | - |
| `anim_events` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 88 (0x58) | - | - | - |
| `animgraph` | [AI\_BaseNPCAnimGraph\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_BaseNPCAnimGraph_DebugSnapshotData_t) | 112 (0x70) | - | - | - |
| `navigator` | [AI\_Navigator\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_Navigator_DebugSnapshotData_t) | 184 (0xB8) | - | - | - |
| `motorServices` | [AI\_MotorServices\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_MotorServices_DebugSnapshotData_t) | 264 (0x0108) | - | - | - |
| `facingServices` | [AI\_FacingServices\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_FacingServices_DebugSnapshotData_t) | 320 (0x0140) | - | - | - |

## Inherited Fields From DebugSnapshotBaseStructuredData\_t

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_BaseNPC\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_BaseNPC_DebugSnapshotData_t) | class | differs |

