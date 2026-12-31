> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseUserCmdPB"
navbar: dynamic
asidebar: hide
---
# CBaseUserCmdPB

Protobuf message in module `usercmd`.

## Summary

- Kind: `message`
- Module: `usercmd`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `legacy_command_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `prediction_offset_ticks_x256` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `buttons_pb` | [CInButtonStatePB](/cs2/dumped_data/protobuf/usercmd/CInButtonStatePB)? | - | - | - | - |
| `viewangles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `forwardmove` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `leftmove` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `upmove` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `impulse` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `weaponselect` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `random_seed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mousedx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mousedy` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pawn_entity_handle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `subtick_moves` | [CSubtickMoveStep](/cs2/dumped_data/protobuf/usercmd/CSubtickMoveStep)\[\] | - | - | - | - |
| `move_crc` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `consumed_server_angle_changes` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cmd_flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `execution_notes` | [CBaseUserCmdExecutionNotes](/cs2/dumped_data/protobuf/usercmd/CBaseUserCmdExecutionNotes)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSGOUserCmdPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOUserCmdPB) | `base` | cs\_usercmd | - |
| [CUserCmdBasePB](/cs2/dumped_data/protobuf/usercmd/CUserCmdBasePB) | `base` | usercmd | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usercmd | [CBaseUserCmdPB](/deadlock/dumped_data/protobuf/usercmd/CBaseUserCmdPB) | class | differs |

