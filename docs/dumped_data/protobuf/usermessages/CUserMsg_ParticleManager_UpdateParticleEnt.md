> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_UpdateParticleEnt"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_UpdateParticleEnt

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
| `control_point` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entity_handle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attach_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attachment` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `fallback_position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `include_wearables` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `offset_position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `offset_angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `update_particle_ent` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_UpdateParticleEnt](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleEnt) | class | differs |

