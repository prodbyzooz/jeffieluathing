> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_CreatePhysicsSim"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_CreatePhysicsSim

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
| `prop_group_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `use_high_quality_simulation` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `max_particle_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `create_physics_sim` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_CreatePhysicsSim](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_CreatePhysicsSim) | class | differs |

