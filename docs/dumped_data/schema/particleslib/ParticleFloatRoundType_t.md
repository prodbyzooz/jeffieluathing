> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFloatRoundType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFloatRoundType\_t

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
| `PF_ROUND_TYPE_NEAREST` | `0` | `0x00` | - |
| `PF_ROUND_TYPE_FLOOR` | `1` | `0x01` | - |
| `PF_ROUND_TYPE_CEIL` | `2` | `0x02` | - |
| `PF_ROUND_TYPE_COUNT` | `3` | `0x03` | - |
| `PF_ROUND_TYPE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | `m_nRoundType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleFloatRoundType\_t](/deadlock/dumped_data/schema/particleslib/ParticleFloatRoundType_t) | enum | identical |

