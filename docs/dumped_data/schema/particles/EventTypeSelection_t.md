> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventTypeSelection_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EventTypeSelection\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2048

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_EVENT_TYPE_MASK_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `PARTICLE_EVENT_TYPE_MASK_SPAWNED` | `1` | `0x01` | `MPropertyFriendlyName`: "Spawned" |
| `PARTICLE_EVENT_TYPE_MASK_KILLED` | `2` | `0x02` | `MPropertyFriendlyName`: "Killed" |
| `PARTICLE_EVENT_TYPE_MASK_COLLISION` | `4` | `0x04` | `MPropertyFriendlyName`: "Collision" |
| `PARTICLE_EVENT_TYPE_MASK_FIRST_COLLISION` | `8` | `0x08` | `MPropertyFriendlyName`: "First Collision" |
| `PARTICLE_EVENT_TYPE_MASK_COLLISION_STOPPED` | `16` | `0x10` | `MPropertyFriendlyName`: "Stopped on Collision" |
| `PARTICLE_EVENT_TYPE_MASK_KILLED_ON_COLLISION` | `32` | `0x20` | `MPropertyFriendlyName`: "Killed on Collision" |
| `PARTICLE_EVENT_TYPE_MASK_USER_1` | `64` | `0x40` | `MPropertyFriendlyName`: "User Event 1" |
| `PARTICLE_EVENT_TYPE_MASK_USER_2` | `128` | `0x80` | `MPropertyFriendlyName`: "User Event 2" |
| `PARTICLE_EVENT_TYPE_MASK_USER_3` | `256` | `0x0100` | `MPropertyFriendlyName`: "User Event 3" |
| `PARTICLE_EVENT_TYPE_MASK_USER_4` | `512` | `0x0200` | `MPropertyFriendlyName`: "User Event 4" |
| `PARTICLE_EVENT_TYPE_MASK_KILLED_ON_CULL` | `1024` | `0x0400` | `MPropertyFriendlyName`: "Killed by Cull" |
| `PARTICLE_EVENT_TYPE_MASK_CULLED_ON_SPAWN` | `2048` | `0x0800` | `MPropertyFriendlyName`: "Culled on Spawn" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_InitFromParentKilled](/cs2/dumped_data/schema/particles/C_INIT_InitFromParentKilled) | `m_nEventType` | particles | - |
| [C\_OP\_ContinuousEmitter](/cs2/dumped_data/schema/particles/C_OP_ContinuousEmitter) | `m_nEventType` | particles | - |
| [C\_OP\_CreateParticleSystemRenderer](/cs2/dumped_data/schema/particles/C_OP_CreateParticleSystemRenderer) | `m_nEventType` | particles | - |
| [C\_OP\_GameDecalRenderer](/cs2/dumped_data/schema/particles/C_OP_GameDecalRenderer) | `m_nEventType` | particles | - |
| [C\_OP\_InstantaneousEmitter](/cs2/dumped_data/schema/particles/C_OP_InstantaneousEmitter) | `m_nEventType` | particles | - |
| [C\_OP\_RenderVolumetricEmitter](/cs2/dumped_data/schema/particles/C_OP_RenderVolumetricEmitter) | `m_nEventType` | particles | - |
| [C\_OP\_SetUserEvent](/cs2/dumped_data/schema/particles/C_OP_SetUserEvent) | `m_nRisingEventType` | particles | - |
| [C\_OP\_SetUserEvent](/cs2/dumped_data/schema/particles/C_OP_SetUserEvent) | `m_nFallingEventType` | particles | - |
| [C\_OP\_WaterImpulseRenderer](/cs2/dumped_data/schema/particles/C_OP_WaterImpulseRenderer) | `m_nEventType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [EventTypeSelection\_t](/deadlock/dumped_data/schema/particles/EventTypeSelection_t) | enum | identical |

