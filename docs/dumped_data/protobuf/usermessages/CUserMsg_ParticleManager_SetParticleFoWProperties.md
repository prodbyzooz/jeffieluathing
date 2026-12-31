> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_SetParticleFoWProperties"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_SetParticleFoWProperties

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
| `fow_control_point` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `fow_control_point2` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `fow_radius` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `set_particle_fow_properties` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_SetParticleFoWProperties](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleFoWProperties) | class | differs |

