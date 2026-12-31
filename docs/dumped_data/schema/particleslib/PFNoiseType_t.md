> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PFNoiseType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PFNoiseType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PF_NOISE_TYPE_PERLIN` | `0` | `0x00` | - |
| `PF_NOISE_TYPE_SIMPLEX` | `1` | `0x01` | - |
| `PF_NOISE_TYPE_WORLEY` | `2` | `0x02` | - |
| `PF_NOISE_TYPE_CURL` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nNoiseType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [PFNoiseType\_t](/deadlock/dumped_data/schema/particleslib/PFNoiseType_t) | enum | identical |

