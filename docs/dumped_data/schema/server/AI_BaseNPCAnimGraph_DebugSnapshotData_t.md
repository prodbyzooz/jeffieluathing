> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AI_BaseNPCAnimGraph_DebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# AI\_BaseNPCAnimGraph\_DebugSnapshotData\_t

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

- `MPropertyFriendlyName`: "AnimGraph"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `ag2_update_id` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `e_action_desired` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `e_action_handshake_restart` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `e_action_handshake_body_authority_current` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `e_action_handshake_body_authority_desired` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `e_movement_type_desired` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `e_movement_handshake_restart` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `e_movement_handshake_body_authority_current` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `e_movement_handshake_body_authority_desired` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AI\_BaseNPC\_DebugSnapshotData\_t](/cs2/dumped_data/schema/server/AI_BaseNPC_DebugSnapshotData_t) | `animgraph` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AI\_BaseNPCAnimGraph\_DebugSnapshotData\_t](/deadlock/dumped_data/schema/server/AI_BaseNPCAnimGraph_DebugSnapshotData_t) | class | differs |

