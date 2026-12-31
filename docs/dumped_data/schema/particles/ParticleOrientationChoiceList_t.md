> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleOrientationChoiceList_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleOrientationChoiceList\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_ORIENTATION_SCREEN_ALIGNED` | `0` | `0x00` | `MPropertyFriendlyName`: "Screen Align" |
| `PARTICLE_ORIENTATION_SCREEN_Z_ALIGNED` | `1` | `0x01` | `MPropertyFriendlyName`: "Screen-Z Align" |
| `PARTICLE_ORIENTATION_WORLD_Z_ALIGNED` | `2` | `0x02` | `MPropertyFriendlyName`: "World-Z Align" |
| `PARTICLE_ORIENTATION_ALIGN_TO_PARTICLE_NORMAL` | `3` | `0x03` | `MPropertyFriendlyName`: "Particle Normal Align" |
| `PARTICLE_ORIENTATION_SCREENALIGN_TO_PARTICLE_NORMAL` | `4` | `0x04` | `MPropertyFriendlyName`: "Screen & Particle Normal Align" |
| `PARTICLE_ORIENTATION_FULL_3AXIS_ROTATION` | `5` | `0x05` | `MPropertyFriendlyName`: "Full 3-Axis Rotation" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderRopes](/cs2/dumped_data/schema/particles/C_OP_RenderRopes) | `m_nOrientationType` | particles | - |
| [C\_OP\_RenderSprites](/cs2/dumped_data/schema/particles/C_OP_RenderSprites) | `m_nOrientationType` | particles | - |
| [CBaseTrailRenderer](/cs2/dumped_data/schema/particles/CBaseTrailRenderer) | `m_nOrientationType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleOrientationChoiceList\_t](/deadlock/dumped_data/schema/particles/ParticleOrientationChoiceList_t) | enum | identical |

