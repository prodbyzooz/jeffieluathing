> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_UpdateFan"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_UpdateFan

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
| `fan_origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `fan_origin_offset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `fan_direction` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `fan_ramp_ratio` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `bounds_mins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `bounds_maxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `update_fan` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_UpdateFan](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateFan) | class | differs |

