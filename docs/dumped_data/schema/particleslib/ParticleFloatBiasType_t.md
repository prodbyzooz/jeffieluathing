> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFloatBiasType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFloatBiasType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PF_BIAS_TYPE_STANDARD` | `0` | `0x00` | - |
| `PF_BIAS_TYPE_GAIN` | `1` | `0x01` | - |
| `PF_BIAS_TYPE_EXPONENTIAL` | `2` | `0x02` | - |
| `PF_BIAS_TYPE_COUNT` | `3` | `0x03` | - |
| `PF_BIAS_TYPE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nBiasType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleFloatBiasType\_t](/deadlock/dumped_data/schema/particleslib/ParticleFloatBiasType_t) | enum | identical |

