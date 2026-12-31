> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager_SetParticleNamedValueContext"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager\_SetParticleNamedValueContext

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
| `float_values` | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext\_FloatContextValue](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext_FloatContextValue)\[\] | - | - | - | - |
| `vector_values` | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext\_VectorContextValue](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext_VectorContextValue)\[\] | - | - | - | - |
| `transform_values` | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext\_TransformContextValue](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext_TransformContextValue)\[\] | - | - | - | - |
| `ehandle_values` | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext\_EHandleContext](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext_EHandleContext)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CUserMsg\_ParticleManager](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | `set_named_value_context` | usermessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext) | class | differs |

