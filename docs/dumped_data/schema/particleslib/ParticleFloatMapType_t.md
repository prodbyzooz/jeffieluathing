> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFloatMapType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFloatMapType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 10

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PF_MAP_TYPE_DIRECT` | `0` | `0x00` | - |
| `PF_MAP_TYPE_MULT` | `1` | `0x01` | - |
| `PF_MAP_TYPE_REMAP` | `2` | `0x02` | - |
| `PF_MAP_TYPE_REMAP_BIASED` | `3` | `0x03` | - |
| `PF_MAP_TYPE_CURVE` | `4` | `0x04` | - |
| `PF_MAP_TYPE_NOTCHED` | `5` | `0x05` | - |
| `PF_MAP_TYPE_ROUND` | `6` | `0x06` | - |
| `PF_MAP_TYPE_MIN` | `7` | `0x07` | - |
| `PF_MAP_TYPE_MAX` | `8` | `0x08` | - |
| `PF_MAP_TYPE_MOD` | `9` | `0x09` | - |
| `PF_MAP_TYPE_COUNT` | `10` | `0x0A` | - |
| `PF_MAP_TYPE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nMapType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleFloatMapType\_t](/deadlock/dumped_data/schema/particleslib/ParticleFloatMapType_t) | enum | identical |

