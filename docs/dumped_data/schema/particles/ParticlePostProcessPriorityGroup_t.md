> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticlePostProcessPriorityGroup_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticlePostProcessPriorityGroup\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_POST_PROCESS_PRIORITY_LEVEL_VOLUME` | `0` | `0x00` | `MPropertyFriendlyName`: "Level Volume" |
| `PARTICLE_POST_PROCESS_PRIORITY_LEVEL_OVERRIDE` | `1` | `0x01` | `MPropertyFriendlyName`: "Level Override" |
| `PARTICLE_POST_PROCESS_PRIORITY_GAMEPLAY_EFFECT` | `2` | `0x02` | `MPropertyFriendlyName`: "Gameplay Effect" |
| `PARTICLE_POST_PROCESS_PRIORITY_GAMEPLAY_STATE_LOW` | `3` | `0x03` | `MPropertyFriendlyName`: "Gameplay State Low" |
| `PARTICLE_POST_PROCESS_PRIORITY_GAMEPLAY_STATE_HIGH` | `4` | `0x04` | `MPropertyFriendlyName`: "Gameplay State High" |
| `PARTICLE_POST_PROCESS_PRIORITY_GLOBAL_UI` | `5` | `0x05` | `MPropertyFriendlyName`: "Global UI" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderPostProcessing](/cs2/dumped_data/schema/particles/C_OP_RenderPostProcessing) | `m_nPriority` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticlePostProcessPriorityGroup\_t](/deadlock/dumped_data/schema/particles/ParticlePostProcessPriorityGroup_t) | enum | identical |

