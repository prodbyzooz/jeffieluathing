> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleDirectionNoiseType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleDirectionNoiseType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_DIR_NOISE_PERLIN` | `0` | `0x00` | `MPropertyFriendlyName`: "Perlin" |
| `PARTICLE_DIR_NOISE_CURL` | `1` | `0x01` | `MPropertyFriendlyName`: "Curl" |
| `PARTICLE_DIR_NOISE_WORLEY_BASIC` | `2` | `0x02` | `MPropertyFriendlyName`: "Worley" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_CurlNoiseForce](/cs2/dumped_data/schema/particles/C_OP_CurlNoiseForce) | `m_nNoiseType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleDirectionNoiseType\_t](/deadlock/dumped_data/schema/particleslib/ParticleDirectionNoiseType_t) | enum | identical |

