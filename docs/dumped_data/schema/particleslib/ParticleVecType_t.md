> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleVecType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleVecType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 19

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PVEC_TYPE_LITERAL` | `0` | `0x00` | - |
| `PVEC_TYPE_LITERAL_COLOR` | `1` | `0x01` | - |
| `PVEC_TYPE_NAMED_VALUE` | `2` | `0x02` | - |
| `PVEC_TYPE_PARTICLE_VECTOR` | `3` | `0x03` | - |
| `PVEC_TYPE_PARTICLE_INITIAL_VECTOR` | `4` | `0x04` | - |
| `PVEC_TYPE_PARTICLE_VELOCITY` | `5` | `0x05` | - |
| `PVEC_TYPE_PARTICLE_GRAVITY` | `6` | `0x06` | - |
| `PVEC_TYPE_CP_VALUE` | `7` | `0x07` | - |
| `PVEC_TYPE_CP_RELATIVE_POSITION` | `8` | `0x08` | - |
| `PVEC_TYPE_CP_RELATIVE_DIR` | `9` | `0x09` | - |
| `PVEC_TYPE_CP_RELATIVE_RANDOM_DIR` | `10` | `0x0A` | - |
| `PVEC_TYPE_FLOAT_COMPONENTS` | `11` | `0x0B` | - |
| `PVEC_TYPE_FLOAT_INTERP_CLAMPED` | `12` | `0x0C` | - |
| `PVEC_TYPE_FLOAT_INTERP_OPEN` | `13` | `0x0D` | - |
| `PVEC_TYPE_FLOAT_INTERP_GRADIENT` | `14` | `0x0E` | - |
| `PVEC_TYPE_RANDOM_UNIFORM` | `15` | `0x0F` | - |
| `PVEC_TYPE_RANDOM_UNIFORM_OFFSET` | `16` | `0x10` | - |
| `PVEC_TYPE_CP_DELTA` | `17` | `0x11` | - |
| `PVEC_TYPE_CLOSEST_CAMERA_POSITION` | `18` | `0x12` | - |
| `PVEC_TYPE_COUNT` | `19` | `0x13` | - |
| `PVEC_TYPE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleVecInput](/cs2/dumped_data/schema/particleslib/CParticleVecInput) | `m_nType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleVecType\_t](/deadlock/dumped_data/schema/particleslib/ParticleVecType_t) | enum | identical |

