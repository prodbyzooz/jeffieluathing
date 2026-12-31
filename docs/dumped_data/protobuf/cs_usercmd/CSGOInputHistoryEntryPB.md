> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSGOInputHistoryEntryPB"
navbar: dynamic
asidebar: hide
---
# CSGOInputHistoryEntryPB

Protobuf message in module `cs_usercmd`.

## Summary

- Kind: `message`
- Module: `cs_usercmd`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `view_angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `render_tick_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `render_tick_fraction` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `player_tick_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_tick_fraction` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `cl_interp` | [CSGOInterpolationInfoPB\_CL](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInterpolationInfoPB_CL)? | - | - | - | - |
| `sv_interp0` | [CSGOInterpolationInfoPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInterpolationInfoPB)? | - | - | - | - |
| `sv_interp1` | [CSGOInterpolationInfoPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInterpolationInfoPB)? | - | - | - | - |
| `player_interp` | [CSGOInterpolationInfoPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInterpolationInfoPB)? | - | - | - | - |
| `frame_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `target_ent_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `shoot_position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `target_head_pos_check` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `target_abs_pos_check` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `target_abs_ang_check` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSGOUserCmdPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOUserCmdPB) | `input_history` | cs\_usercmd | - |

