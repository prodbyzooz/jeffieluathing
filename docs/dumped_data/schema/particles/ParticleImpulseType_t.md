> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleImpulseType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleImpulseType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 16

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `IMPULSE_TYPE_NONE` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `IMPULSE_TYPE_GENERIC` | `1` | `0x01` | `MPropertyFriendlyName`: "Generic" |
| `IMPULSE_TYPE_ROPE` | `2` | `0x02` | `MPropertyFriendlyName`: "Rope" |
| `IMPULSE_TYPE_EXPLOSION` | `4` | `0x04` | `MPropertyFriendlyName`: "Explosion" |
| `IMPULSE_TYPE_EXPLOSION_UNDERWATER` | `8` | `0x08` | `MPropertyFriendlyName`: "Underwater Explosion" |
| `IMPULSE_TYPE_PARTICLE_SYSTEM` | `16` | `0x10` | `MPropertyFriendlyName`: "Particle System" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_CreateParticleImpulse](/cs2/dumped_data/schema/particles/C_INIT_CreateParticleImpulse) | `m_nImpulseType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleImpulseType\_t](/deadlock/dumped_data/schema/particles/ParticleImpulseType_t) | enum | identical |

