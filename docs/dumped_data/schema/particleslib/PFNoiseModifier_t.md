> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PFNoiseModifier_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PFNoiseModifier\_t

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
| `PF_NOISE_MODIFIER_NONE` | `0` | `0x00` | - |
| `PF_NOISE_MODIFIER_LINES` | `1` | `0x01` | - |
| `PF_NOISE_MODIFIER_CLUMPS` | `2` | `0x02` | - |
| `PF_NOISE_MODIFIER_RINGS` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nNoiseModifier` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [PFNoiseModifier\_t](/deadlock/dumped_data/schema/particleslib/PFNoiseModifier_t) | enum | identical |

