> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_DestroyParticleNamed"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_DestroyParticleNamed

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
| `entity_handle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `destroy_immediately` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `play_endcap` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `destroy_particle_named` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_DestroyParticleNamed](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_DestroyParticleNamed) | class | differs |

