> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_GroundRootMotionMotor_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_GroundRootMotionMotor\_DebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `DebugSnapshotBaseStructuredData_t`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Ground Root Motion Motor"

## Inheritance

- [DebugSnapshotBaseStructuredData\_t](/cs2/dumped_data/schema/server/DebugSnapshotBaseStructuredData_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `desired_movement_gait_set` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `desired_movement_gait` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `current_movement_gait_set` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `current_movement_gait` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `movement_setting_id` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `gait_switch_blocked_reason` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `b_goal_completion_allowed` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |
| `state` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |
| `n_state_active_tick_count` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `b_has_path` | [boolean](/cs2/api_reference/lua/base#boolean) | 76 (0x4C) | - | - | - |
| `f_remaining_ground_path_length` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `f_current_speed` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `move_type` | [string](/cs2/api_reference/lua/base#string) | 88 (0x58) | - | - | - |
| `f_forward_strafing_angle_actual` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `f_forward_strafing_angle_desired` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `f_forward_strafing_angle_committed` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `f_current_lean` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `f_target_lean` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `vec_events` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AI\_GroundRootMotionMotor\_DebugSnapshotData\_t.Event\_t](/cs2/dumped_data/schema/server/AI_GroundRootMotionMotor_DebugSnapshotData_t::Event_t)&gt; | 120 (0x78) | - | - | - |

## Inherited Fields From DebugSnapshotBaseStructuredData\_t

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_GroundRootMotionMotor\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_GroundRootMotionMotor_DebugSnapshotData_t) | class | differs |

