> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleCollisionGroup_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleCollisionGroup\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 4
- `Max`: 24

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_COLLISION_GROUP_DEFAULT` | `4` | `0x04` | `MPropertyFriendlyName`: "Default" |
| `PARTICLE_COLLISION_GROUP_DEBRIS` | `5` | `0x05` | `MPropertyFriendlyName`: "Debris" |
| `PARTICLE_COLLISION_GROUP_INTERACTIVE` | `7` | `0x07` | `MPropertyFriendlyName`: "Interactive" |
| `PARTICLE_COLLISION_GROUP_PLAYER` | `8` | `0x08` | `MPropertyFriendlyName`: "Player" |
| `PARTICLE_COLLISION_GROUP_VEHICLE` | `10` | `0x0A` | `MPropertyFriendlyName`: "Vehicle" |
| `PARTICLE_COLLISION_GROUP_NPC` | `12` | `0x0C` | `MPropertyFriendlyName`: "NPC" |
| `PARTICLE_COLLISION_GROUP_PROPS` | `24` | `0x18` | `MPropertyFriendlyName`: "Props" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_GameDecalRenderer](/cs2/dumped_data/schema/particles/C_OP_GameDecalRenderer) | `m_nCollisionGroup` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleCollisionGroup\_t](/deadlock/dumped_data/schema/particles/ParticleCollisionGroup_t) | enum | identical |

