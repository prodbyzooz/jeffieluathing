> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_AddFan"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_AddFan

Protobuf message in module `usermessages`.

## Summary

- Kind: `message`
- Module: `usermessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `active` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `bounds_mins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `bounds_maxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `fan_origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `fan_origin_offset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `fan_direction` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `force` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `fan_force_curve` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `falloff` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `pull_towards_point` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `curve_min_dist` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `curve_max_dist` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `fan_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cone_start_radius` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `cone_end_radius` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `cone_length` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `entity_handle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attachment_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `add_fan` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_AddFan](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_AddFan) | class | differs |

