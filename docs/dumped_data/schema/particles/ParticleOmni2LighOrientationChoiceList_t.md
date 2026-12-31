> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleOmni2LighOrientationChoiceList_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleOmni2LighOrientationChoiceList\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_OMNI2_LIGHT_ORIENTATION_ROTATIONS` | `0` | `0x00` | `MPropertyFriendlyName`: "Rotations" |
| `PARTICLE_OMNI2_LIGHT_ORIENTATION_NORMAL` | `1` | `0x01` | `MPropertyFriendlyName`: "Normal" |
| `PARTICLE_OMNI2_LIGHT_ORIENTATION_NORMAL_ROLL` | `2` | `0x02` | `MPropertyFriendlyName`: "Normal with Roll" |
| `PARTICLE_OMNI2_LIGHT_ORIENTATION_TARGET` | `3` | `0x03` | `MPropertyFriendlyName`: "Target" |
| `PARTICLE_OMNI2_LIGHT_ORIENTATION_TARGET_ROLL` | `4` | `0x04` | `MPropertyFriendlyName`: "Target with Roll" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderOmni2Light](/cs2/dumped_data/schema/particles/C_OP_RenderOmni2Light) | `m_nOrientationType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleOmni2LighOrientationChoiceList\_t](/deadlock/dumped_data/schema/particles/ParticleOmni2LighOrientationChoiceList_t) | enum | identical |

