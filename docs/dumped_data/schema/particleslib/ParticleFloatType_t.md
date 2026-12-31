> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFloatType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFloatType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 32

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PF_TYPE_LITERAL` | `0` | `0x00` | - |
| `PF_TYPE_NAMED_VALUE` | `1` | `0x01` | - |
| `PF_TYPE_RANDOM_UNIFORM` | `2` | `0x02` | - |
| `PF_TYPE_RANDOM_BIASED` | `3` | `0x03` | - |
| `PF_TYPE_COLLECTION_AGE` | `4` | `0x04` | - |
| `PF_TYPE_ENDCAP_AGE` | `5` | `0x05` | - |
| `PF_TYPE_CONTROL_POINT_COMPONENT` | `6` | `0x06` | - |
| `PF_TYPE_CONTROL_POINT_CHANGE_AGE` | `7` | `0x07` | - |
| `PF_TYPE_CONTROL_POINT_SPEED` | `8` | `0x08` | - |
| `PF_TYPE_CONTROL_POINT_DISTANCE` | `9` | `0x09` | - |
| `PF_TYPE_PARTICLE_DETAIL_LEVEL` | `10` | `0x0A` | - |
| `PF_TYPE_CONCURRENT_DEF_COUNT` | `11` | `0x0B` | - |
| `PF_TYPE_CLOSEST_CAMERA_DISTANCE` | `12` | `0x0C` | - |
| `PF_TYPE_SNAPSHOT_COUNT` | `13` | `0x0D` | - |
| `PF_TYPE_SNAPSHOT_CHANGED` | `14` | `0x0E` | - |
| `PF_TYPE_CONTROL_POINT_IS_SET` | `15` | `0x0F` | - |
| `PF_TYPE_RENDERER_CAMERA_DISTANCE` | `16` | `0x10` | - |
| `PF_TYPE_RENDERER_CAMERA_DOT_PRODUCT` | `17` | `0x11` | - |
| `PF_TYPE_PARTICLE_NOISE` | `18` | `0x12` | - |
| `PF_TYPE_PARTICLE_AGE` | `19` | `0x13` | - |
| `PF_TYPE_PARTICLE_AGE_NORMALIZED` | `20` | `0x14` | - |
| `PF_TYPE_PARTICLE_FLOAT` | `21` | `0x15` | - |
| `PF_TYPE_PARTICLE_INITIAL_FLOAT` | `22` | `0x16` | - |
| `PF_TYPE_PARTICLE_VECTOR_COMPONENT` | `23` | `0x17` | - |
| `PF_TYPE_PARTICLE_INITIAL_VECTOR_COMPONENT` | `24` | `0x18` | - |
| `PF_TYPE_PARTICLE_SPEED` | `25` | `0x19` | - |
| `PF_TYPE_PARTICLE_NUMBER` | `26` | `0x1A` | - |
| `PF_TYPE_PARTICLE_NUMBER_NORMALIZED` | `27` | `0x1B` | - |
| `PF_TYPE_PARTICLE_ROPE_SEGMENT` | `28` | `0x1C` | - |
| `PF_TYPE_PARTICLE_ROPE_SEGMENT_NORMALIZED` | `29` | `0x1D` | - |
| `PF_TYPE_PARTICLE_SCREENSPACE_CAMERA_DISTANCE` | `30` | `0x1E` | - |
| `PF_TYPE_PARTICLE_SCREENSPACE_CAMERA_DOT_PRODUCT` | `31` | `0x1F` | - |
| `PF_TYPE_COUNT` | `32` | `0x20` | - |
| `PF_TYPE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleFloatType\_t](/deadlock/dumped_data/schema/particleslib/ParticleFloatType_t) | enum | identical |

