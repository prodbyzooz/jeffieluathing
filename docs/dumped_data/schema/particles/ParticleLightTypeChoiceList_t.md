> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleLightTypeChoiceList_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleLightTypeChoiceList\_t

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
| `PARTICLE_LIGHT_TYPE_POINT` | `0` | `0x00` | `MPropertyFriendlyName`: "Omni Light" |
| `PARTICLE_LIGHT_TYPE_SPOT` | `1` | `0x01` | `MPropertyFriendlyName`: "Spot Light" |
| `PARTICLE_LIGHT_TYPE_FX` | `2` | `0x02` | `MPropertyFriendlyName`: "FX Light" |
| `PARTICLE_LIGHT_TYPE_CAPSULE` | `3` | `0x03` | `MPropertyFriendlyName`: "Capsule Light" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderStandardLight](/cs2/dumped_data/schema/particles/C_OP_RenderStandardLight) | `m_nLightType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleLightTypeChoiceList\_t](/deadlock/dumped_data/schema/particles/ParticleLightTypeChoiceList_t) | enum | identical |

