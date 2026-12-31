> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_MotorServices_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_MotorServices\_DebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Motor Services"
- `MDebugSnapshotDataRenderFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `active_motor` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `desired_speed` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `motor_velocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `motor_path` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AI\_MotorServices\_DebugSnapshotData\_t.MotorPathWaypoint\_t](/cs2/dumped_data/schema/server/AI_MotorServices_DebugSnapshotData_t::MotorPathWaypoint_t)&gt; | 24 (0x18) | - | - | - |
| `ground_entity_debug_name` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_BaseNPC\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_BaseNPC_DebugSnapshotData_t) | `motorServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_MotorServices\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_MotorServices_DebugSnapshotData_t) | class | differs |

