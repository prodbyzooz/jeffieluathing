> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_CreateParticle"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_CreateParticle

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
| `particle_name_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attach_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entity_handle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entity_handle_for_modifiers` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `apply_voice_ban_rules` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `team_behavior` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `control_point_configuration` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `cluster` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `endcap_time` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `aggregation_position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `create_particle` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_CreateParticle](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_CreateParticle) | class | differs |

