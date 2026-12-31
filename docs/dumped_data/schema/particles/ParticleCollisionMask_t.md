> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleCollisionMask_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleCollisionMask\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `8 (0x08)`
- Size bytes: `8`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 1847297

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_MASK_OPAQUE` | `128` | `0x80` | `MPropertyFriendlyName`: "Mask Opaque" |
| `PARTICLE_MASK_WATER` | `98304` | `0x018000` | `MPropertyFriendlyName`: "Mask Water" |
| `PARTICLE_MASK_SOLID` | `798721` | `0x0C3001` | `MPropertyFriendlyName`: "Mask Solid" |
| `PARTICLE_MASK_DEFAULTPLAYERSOLID` | `798737` | `0x0C3011` | `MPropertyFriendlyName`: "Mask Player Solid" |
| `PARTICLE_MASK_NPCSOLID` | `798753` | `0x0C3021` | `MPropertyFriendlyName`: "Mask NPC Solid" |
| `PARTICLE_MASK_SOLID_WATER` | `897025` | `0x0DB001` | `MPropertyFriendlyName`: "Mask Solid and Water" |
| `PARTICLE_MASK_SHOT_BRUSHONLY` | `1052673` | `0x101001` | `MPropertyFriendlyName`: "Mask Shot Brush Only" |
| `PARTICLE_MASK_SHOT` | `1839107` | `0x1C1003` | `MPropertyFriendlyName`: "Mask Shot (raycasted bullets)" |
| `PARTICLE_MASK_SHOT_HULL` | `1847297` | `0x1C3001` | `MPropertyFriendlyName`: "Mask Shot Hull (non-raycasted)" |
| `PARTICLE_MASK_ALL` | `-1` | `0xFFFFFFFFFFFFFFFF` | `MPropertyFriendlyName`: "Mask All" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_GameDecalRenderer](/cs2/dumped_data/schema/particles/C_OP_GameDecalRenderer) | `m_nInteractionMask` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleCollisionMask\_t](/deadlock/dumped_data/schema/particles/ParticleCollisionMask_t) | enum | identical |

