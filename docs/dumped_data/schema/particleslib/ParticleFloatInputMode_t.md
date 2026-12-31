> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFloatInputMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFloatInputMode\_t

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
| `PF_INPUT_MODE_CLAMPED` | `0` | `0x00` | - |
| `PF_INPUT_MODE_LOOPED` | `1` | `0x01` | - |
| `PF_INPUT_MODE_COUNT` | `2` | `0x02` | - |
| `PF_INPUT_MODE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nInputMode` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleFloatInputMode\_t](/deadlock/dumped_data/schema/particleslib/ParticleFloatInputMode_t) | enum | identical |

