> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleHitboxBiasType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleHitboxBiasType\_t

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
| `PARTICLE_HITBOX_BIAS_ENTITY` | `0` | `0x00` | `MPropertyFriendlyName`: "Bias relative to Entity" |
| `PARTICLE_HITBOX_BIAS_HITBOX` | `1` | `0x01` | `MPropertyFriendlyName`: "Bias relative to Hitbox" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_CreateOnModelAtHeight](/cs2/dumped_data/schema/particles/C_INIT_CreateOnModelAtHeight) | `m_nBiasType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleHitboxBiasType\_t](/deadlock/dumped_data/schema/particles/ParticleHitboxBiasType_t) | enum | identical |

