> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_Navigator_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_Navigator\_DebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Navigator"
- `MDebugSnapshotDataRenderFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `s_movement_id` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `s_movement_serial_number` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `s_goal_source_location` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `last_waypoint_pos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `goal_location` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |
| `waypoints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AI\_Navigator\_DebugSnapshotData\_t.Waypoint\_t](/cs2/dumped_data/schema/server/AI_Navigator_DebugSnapshotData_t::Waypoint_t)&gt; | 48 (0x30) | - | - | - |
| `s_arrival_movement_gait_set` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_BaseNPC\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_BaseNPC_DebugSnapshotData_t) | `navigator` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_Navigator\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_Navigator_DebugSnapshotData_t) | class | differs |

