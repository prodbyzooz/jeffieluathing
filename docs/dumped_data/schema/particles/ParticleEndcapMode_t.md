> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleEndcapMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleEndcapMode\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_ENDCAP_ENDCAP_OFF` | `0` | `0x00` | `MPropertyFriendlyName`: "Disabled During Endcap" |
| `PARTICLE_ENDCAP_ENDCAP_ON` | `1` | `0x01` | `MPropertyFriendlyName`: "Only Enabled During Endcap" |
| `PARTICLE_ENDCAP_ALWAYS_ON` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Always Enabled" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) | `m_nOpEndCapState` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleEndcapMode\_t](/deadlock/dumped_data/schema/particles/ParticleEndcapMode_t) | enum | identical |

