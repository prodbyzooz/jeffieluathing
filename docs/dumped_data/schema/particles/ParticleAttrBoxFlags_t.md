> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleAttrBoxFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleAttrBoxFlags\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 512

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_ATTR_BOX_FLAGS_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `PARTICLE_ATTR_BOX_FLAGS_WATER` | `1` | `0x01` | `MPropertyFriendlyName`: "Water" |
| `PARTICLE_ATTR_BOX_FLAGS_ON_FIRE` | `2` | `0x02` | `MPropertyFriendlyName`: "On Fire" |
| `PARTICLE_ATTR_BOX_FLAGS_ELECTRIFIED` | `4` | `0x04` | `MPropertyFriendlyName`: "Electrified" |
| `PARTICLE_ATTR_BOX_FLAGS_ASLEEP` | `8` | `0x08` | `MPropertyFriendlyName`: "Asleep" |
| `PARTICLE_ATTR_BOX_FLAGS_FROZEN` | `16` | `0x10` | `MPropertyFriendlyName`: "Frozen" |
| `PARTICLE_ATTR_BOX_FLAGS_TIMED_DECAY` | `32` | `0x20` | `MPropertyFriendlyName`: "Timed Decay" |
| `PARTICLE_ATTR_BOX_FLAGS_DISABLE_NONSTATIC_COLLISION` | `64` | `0x40` | `MPropertyFriendlyName`: "Disable Non-Static Collision" |
| `PARTICLE_ATTR_BOX_FLAGS_WAKE_DECAY` | `128` | `0x80` | `MPropertyFriendlyName`: "Decay From Wake" |
| `PARTICLE_ATTR_BOX_FLAGS_MOTION_DISABLED` | `256` | `0x0100` | `MPropertyFriendlyName`: "Motion Disabled" |
| `PARTICLE_ATTR_BOX_FLAGS_ZERO_GRAVITY` | `512` | `0x0200` | `MPropertyFriendlyName`: "Zero Gravity" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_ClientPhysics](/cs2/dumped_data/schema/particles/C_OP_ClientPhysics) | `m_nForcedStatusEffects` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleAttrBoxFlags\_t](/deadlock/dumped_data/schema/particles/ParticleAttrBoxFlags_t) | enum | identical |

