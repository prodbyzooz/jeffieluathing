> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_FacingServices_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_FacingServices\_DebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Facing Services"
- `MDebugSnapshotDataRenderFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `npc_position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `facing_target_source` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `facing_target` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `schedule_facing_priority` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `strafing_source` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `strafing_enabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |
| `movement_id` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_BaseNPC\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_BaseNPC_DebugSnapshotData_t) | `facingServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_FacingServices\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_FacingServices_DebugSnapshotData_t) | class | differs |

