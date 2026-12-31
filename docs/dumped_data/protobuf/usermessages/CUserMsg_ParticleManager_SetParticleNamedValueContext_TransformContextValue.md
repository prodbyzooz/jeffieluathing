> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_SetParticleNamedValueContext_TransformContextValue"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_SetParticleNamedValueContext\_TransformContextValue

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
| `value_name_hash` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `translation` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager\_SetParticleNamedValueContext](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext) | `transform_values` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext\_TransformContextValue](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext_TransformContextValue) | class | differs |

