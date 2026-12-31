> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticlePinDistance_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticlePinDistance\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 11

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_PIN_DISTANCE_NEIGHBOR` | `0` | `0x00` | `MPropertyFriendlyName`: "Distance to Neighboring Particle" |
| `PARTICLE_PIN_DISTANCE_FARTHEST` | `1` | `0x01` | `MPropertyFriendlyName`: "Distance to Farthest Particle" |
| `PARTICLE_PIN_DISTANCE_FIRST` | `2` | `0x02` | `MPropertyFriendlyName`: "Distance to First Particle" |
| `PARTICLE_PIN_DISTANCE_LAST` | `3` | `0x03` | `MPropertyFriendlyName`: "Distance to Last Particle" |
| `PARTICLE_PIN_DISTANCE_CENTER` | `5` | `0x05` | `MPropertyFriendlyName`: "Distance to Particle System Center" |
| `PARTICLE_PIN_DISTANCE_CP` | `6` | `0x06` | `MPropertyFriendlyName`: "Distance to Control Point" |
| `PARTICLE_PIN_DISTANCE_CP_PAIR_EITHER` | `7` | `0x07` | `MPropertyFriendlyName`: "Distance to Either of Two Control Points" |
| `PARTICLE_PIN_DISTANCE_CP_PAIR_BOTH` | `8` | `0x08` | `MPropertyFriendlyName`: "Distance to Both of Two Control Points" |
| `PARTICLE_PIN_SPEED` | `9` | `0x09` | `MPropertyFriendlyName`: "Particle Speed" |
| `PARTICLE_PIN_COLLECTION_AGE` | `10` | `0x0A` | `MPropertyFriendlyName`: "Collection Age" |
| `PARTICLE_PIN_FLOAT_VALUE` | `11` | `0x0B` | `MPropertyFriendlyName`: "Break Value of &gt;= 1" |
| `PARTICLE_PIN_DISTANCE_NONE` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Don't Break" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_PinParticleToCP](/cs2/dumped_data/schema/particles/C_OP_PinParticleToCP) | `m_nPinBreakType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticlePinDistance\_t](/deadlock/dumped_data/schema/particles/ParticlePinDistance_t) | enum | identical |

