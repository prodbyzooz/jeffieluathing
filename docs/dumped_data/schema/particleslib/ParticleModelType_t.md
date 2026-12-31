> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleModelType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleModelType\_t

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
| `PM_TYPE_INVALID` | `0` | `0x00` | - |
| `PM_TYPE_NAMED_VALUE_MODEL` | `1` | `0x01` | - |
| `PM_TYPE_NAMED_VALUE_EHANDLE` | `2` | `0x02` | - |
| `PM_TYPE_CONTROL_POINT` | `3` | `0x03` | - |
| `PM_TYPE_COUNT` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleModelInput](/cs2/dumped_data/schema/particleslib/CParticleModelInput) | `m_nType` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleModelType\_t](/deadlock/dumped_data/schema/particleslib/ParticleModelType_t) | enum | identical |

