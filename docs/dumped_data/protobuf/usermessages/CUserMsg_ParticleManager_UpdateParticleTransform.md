> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_UpdateParticleTransform"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_UpdateParticleTransform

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
| `position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `orientation` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1)? | - | - | - | - |
| `interpolation_interval` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `update_particle_transform` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_UpdateParticleTransform](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleTransform) | class | differs |

