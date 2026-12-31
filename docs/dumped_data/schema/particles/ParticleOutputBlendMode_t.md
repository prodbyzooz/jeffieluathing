> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleOutputBlendMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleOutputBlendMode\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_OUTPUT_BLEND_MODE_ALPHA` | `0` | `0x00` | `MPropertyFriendlyName`: "Alpha Blend" |
| `PARTICLE_OUTPUT_BLEND_MODE_ADD` | `1` | `0x01` | `MPropertyFriendlyName`: "Additive" |
| `PARTICLE_OUTPUT_BLEND_MODE_BLEND_ADD` | `2` | `0x02` | `MPropertyFriendlyName`: "Blend Add (Pre-Mult Alpha)" |
| `PARTICLE_OUTPUT_BLEND_MODE_HALF_BLEND_ADD` | `3` | `0x03` | `MPropertyFriendlyName`: "Half Blend Add" |
| `PARTICLE_OUTPUT_BLEND_MODE_NEG_HALF_BLEND_ADD` | `4` | `0x04` | `MPropertyFriendlyName`: "Negative Half Blend Add" |
| `PARTICLE_OUTPUT_BLEND_MODE_MOD2X` | `5` | `0x05` | `MPropertyFriendlyName`: "Mod2X" |
| `PARTICLE_OUTPUT_BLEND_MODE_LIGHTEN` | `6` | `0x06` | `MPropertyFriendlyName`: "Lighten" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nOutputBlendMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleOutputBlendMode\_t](/deadlock/dumped_data/schema/particles/ParticleOutputBlendMode_t) | enum | identical |

