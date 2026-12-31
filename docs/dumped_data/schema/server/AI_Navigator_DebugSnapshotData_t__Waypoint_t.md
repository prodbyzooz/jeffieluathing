> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_Navigator_DebugSnapshotData_t::Waypoint_t"
navbar: dynamic
asidebar: hide
---
# AI\_Navigator\_DebugSnapshotData\_t::Waypoint\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24 (0x18)`
- Size bytes: `24`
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
| `is_pathcorner` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_Navigator\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_Navigator_DebugSnapshotData_t) | `waypoints` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_Navigator\_DebugSnapshotData\_t::Waypoint\_t](/deadlock/dumped_data/schema/server/AI_Navigator_DebugSnapshotData_t::Waypoint_t) | class | differs |

