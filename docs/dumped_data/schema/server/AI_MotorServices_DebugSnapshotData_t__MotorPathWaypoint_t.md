> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_MotorServices_DebugSnapshotData_t::MotorPathWaypoint_t"
navbar: dynamic
asidebar: hide
---
# AI\_MotorServices\_DebugSnapshotData\_t::MotorPathWaypoint\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `nav_type` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `flags` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_MotorServices\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_MotorServices_DebugSnapshotData_t) | `motor_path` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_MotorServices\_DebugSnapshotData\_t::MotorPathWaypoint\_t](/deadlock/dumped_data/schema/server/AI_MotorServices_DebugSnapshotData_t::MotorPathWaypoint_t) | class | differs |

