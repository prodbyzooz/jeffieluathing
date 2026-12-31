> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleAttachment_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleAttachment\_t

Schema enum in module `animationsystem`.

## Summary

- Kind: `enum`
- Module: `animationsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 16

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PATTACH_ABSORIGIN` | `0` | `0x00` | - |
| `PATTACH_ABSORIGIN_FOLLOW` | `1` | `0x01` | - |
| `PATTACH_CUSTOMORIGIN` | `2` | `0x02` | - |
| `PATTACH_CUSTOMORIGIN_FOLLOW` | `3` | `0x03` | - |
| `PATTACH_POINT` | `4` | `0x04` | - |
| `PATTACH_POINT_FOLLOW` | `5` | `0x05` | - |
| `PATTACH_EYES_FOLLOW` | `6` | `0x06` | - |
| `PATTACH_OVERHEAD_FOLLOW` | `7` | `0x07` | - |
| `PATTACH_WORLDORIGIN` | `8` | `0x08` | - |
| `PATTACH_ROOTBONE_FOLLOW` | `9` | `0x09` | - |
| `PATTACH_RENDERORIGIN_FOLLOW` | `10` | `0x0A` | - |
| `PATTACH_MAIN_VIEW` | `11` | `0x0B` | - |
| `PATTACH_WATERWAKE` | `12` | `0x0C` | - |
| `PATTACH_CENTER_FOLLOW` | `13` | `0x0D` | - |
| `PATTACH_CUSTOM_GAME_STATE_1` | `14` | `0x0E` | - |
| `PATTACH_HEALTHBAR` | `15` | `0x0F` | - |
| `MAX_PATTACH_TYPES` | `16` | `0x10` | - |
| `PATTACH_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPrecipitationVData](/cs2/dumped_data/schema/client/CPrecipitationVData) | `m_nAttachType` | client | - |
| [CPrecipitationVData](/cs2/dumped_data/schema/server/CPrecipitationVData) | `m_nAttachType` | server | - |
| [CParticleAnimTag](/cs2/dumped_data/schema/animgraphlib/CParticleAnimTag) | `m_attachmentType` | animgraphlib | - |
| [CParticleAnimTag](/cs2/dumped_data/schema/animgraphlib/CParticleAnimTag) | `m_attachmentCP1Type` | animgraphlib | - |
| [CNmParticleEvent](/cs2/dumped_data/schema/animlib/CNmParticleEvent) | `m_attachmentType0` | animlib | - |
| [CNmParticleEvent](/cs2/dumped_data/schema/animlib/CNmParticleEvent) | `m_attachmentType1` | animlib | - |
| [ParticleControlPointDriver\_t](/cs2/dumped_data/schema/particles/ParticleControlPointDriver_t) | `m_iAttachType` | particles | - |
| [ParticleNamedValueConfiguration\_t](/cs2/dumped_data/schema/particleslib/ParticleNamedValueConfiguration_t) | `m_iAttachType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [ParticleAttachment\_t](/deadlock/dumped_data/schema/animationsystem/ParticleAttachment_t) | enum | identical |

