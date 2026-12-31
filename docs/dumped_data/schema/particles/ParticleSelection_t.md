> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleSelection_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleSelection\_t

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
| `PARTICLE_SELECTION_FIRST` | `0` | `0x00` | `MPropertyFriendlyName`: "First/Oldest Particle" |
| `PARTICLE_SELECTION_LAST` | `1` | `0x01` | `MPropertyFriendlyName`: "Last/Newest Particle" |
| `PARTICLE_SELECTION_NUMBER` | `2` | `0x02` | `MPropertyFriendlyName`: "Specified Particle Number" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_PinParticleToCP](/cs2/dumped_data/schema/particles/C_OP_PinParticleToCP) | `m_nParticleSelection` | particles | - |
| [C\_OP\_PinRopeSegmentParticleToParent](/cs2/dumped_data/schema/particles/C_OP_PinRopeSegmentParticleToParent) | `m_nParticleSelection` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleSelection\_t](/deadlock/dumped_data/schema/particles/ParticleSelection_t) | enum | identical |

