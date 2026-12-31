> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleVolumetricSmokeCreationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleVolumetricSmokeCreationType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_VOLUMETRIC_SMOKE_TYPE_CONTINUOUS` | `0` | `0x00` | `MPropertyFriendlyName`: "Continuous Injection From Particles" |
| `PARTICLE_VOLUMETRIC_SMOKE_TYPE_IMPULSE` | `1` | `0x01` | `MPropertyFriendlyName`: "Instant Impulse On Each Particle Event" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderVolumetricEmitter](/cs2/dumped_data/schema/particles/C_OP_RenderVolumetricEmitter) | `m_nCreationType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleVolumetricSmokeCreationType\_t](/deadlock/dumped_data/schema/particles/ParticleVolumetricSmokeCreationType_t) | enum | identical |

