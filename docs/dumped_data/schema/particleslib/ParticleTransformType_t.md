> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleTransformType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleTransformType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PT_TYPE_INVALID` | `0` | `0x00` | - |
| `PT_TYPE_NAMED_VALUE` | `1` | `0x01` | - |
| `PT_TYPE_CONTROL_POINT` | `2` | `0x02` | - |
| `PT_TYPE_CONTROL_POINT_RANGE` | `3` | `0x03` | - |
| `PT_TYPE_COUNT` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleTransformInput](/cs2/dumped_data/schema/particleslib/CParticleTransformInput) | `m_nType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleTransformType\_t](/deadlock/dumped_data/schema/particleslib/ParticleTransformType_t) | enum | identical |

