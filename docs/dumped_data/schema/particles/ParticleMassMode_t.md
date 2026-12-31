> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleMassMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleMassMode\_t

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
| `PARTICLE_MASSMODE_RADIUS_CUBED` | `0` | `0x00` | `MPropertyFriendlyName`: "Radius cubed" |
| `PARTICLE_MASSMODE_RADIUS_SQUARED` | `2` | `0x02` | `MPropertyFriendlyName`: "Radius squared" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleMassCalculationParameters](/cs2/dumped_data/schema/particles/CParticleMassCalculationParameters) | `m_nMassMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleMassMode\_t](/deadlock/dumped_data/schema/particles/ParticleMassMode_t) | enum | identical |

