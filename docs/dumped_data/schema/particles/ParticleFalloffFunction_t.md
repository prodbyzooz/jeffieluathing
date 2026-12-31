> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleFalloffFunction_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleFalloffFunction\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_FALLOFF_CONSTANT` | `0` | `0x00` | `MPropertyFriendlyName`: "Constant - No Falloff" |
| `PARTICLE_FALLOFF_LINEAR` | `1` | `0x01` | `MPropertyFriendlyName`: "Linear Falloff" |
| `PARTICLE_FALLOFF_EXPONENTIAL` | `2` | `0x02` | `MPropertyFriendlyName`: "Exponential Falloff" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_CreateParticleImpulse](/cs2/dumped_data/schema/particles/C_INIT_CreateParticleImpulse) | `m_nFalloffFunction` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleFalloffFunction\_t](/deadlock/dumped_data/schema/particles/ParticleFalloffFunction_t) | enum | identical |

