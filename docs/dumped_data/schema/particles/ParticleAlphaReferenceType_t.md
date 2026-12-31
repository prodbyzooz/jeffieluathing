> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleAlphaReferenceType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleAlphaReferenceType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_ALPHA_REFERENCE_ALPHA_ALPHA` | `0` | `0x00` | `MPropertyFriendlyName`: "Texel Alpha & Particle Alpha & Alpha Reference" |
| `PARTICLE_ALPHA_REFERENCE_OPAQUE_ALPHA` | `1` | `0x01` | `MPropertyFriendlyName`: "Particle Alpha & Alpha Reference" |
| `PARTICLE_ALPHA_REFERENCE_ALPHA_OPAQUE` | `2` | `0x02` | `MPropertyFriendlyName`: "Texel Alpha & Alpha Reference" |
| `PARTICLE_ALPHA_REFERENCE_OPAQUE_OPAQUE` | `3` | `0x03` | `MPropertyFriendlyName`: "Alpha Reference" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nAlphaReferenceType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleAlphaReferenceType\_t](/deadlock/dumped_data/schema/particles/ParticleAlphaReferenceType_t) | enum | identical |

