> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleVRHandChoiceList_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleVRHandChoiceList\_t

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
| `PARTICLE_VRHAND_LEFT` | `0` | `0x00` | `MPropertyFriendlyName`: "Left Hand" |
| `PARTICLE_VRHAND_RIGHT` | `1` | `0x01` | `MPropertyFriendlyName`: "Right Hand" |
| `PARTICLE_VRHAND_CP` | `2` | `0x02` | `MPropertyFriendlyName`: "Specified Via Control Point" |
| `PARTICLE_VRHAND_CP_OBJECT` | `3` | `0x03` | `MPropertyFriendlyName`: "Detect from CP's Object" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderVRHapticEvent](/cs2/dumped_data/schema/particles/C_OP_RenderVRHapticEvent) | `m_nHand` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleVRHandChoiceList\_t](/deadlock/dumped_data/schema/particles/ParticleVRHandChoiceList_t) | enum | identical |

