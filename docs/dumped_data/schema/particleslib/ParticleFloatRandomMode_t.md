> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFloatRandomMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFloatRandomMode\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PF_RANDOM_MODE_CONSTANT` | `0` | `0x00` | - |
| `PF_RANDOM_MODE_VARYING` | `1` | `0x01` | - |
| `PF_RANDOM_MODE_COUNT` | `2` | `0x02` | - |
| `PF_RANDOM_MODE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nRandomMode` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleFloatRandomMode\_t](/deadlock/dumped_data/schema/particleslib/ParticleFloatRandomMode_t) | enum | identical |

