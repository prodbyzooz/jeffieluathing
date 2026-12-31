> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleLightBehaviorChoiceList_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleLightBehaviorChoiceList\_t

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
| `PARTICLE_LIGHT_BEHAVIOR_FOLLOW_DIRECTION` | `0` | `0x00` | `MPropertyFriendlyName`: "Follow Direction" |
| `PARTICLE_LIGHT_BEHAVIOR_ROPE` | `1` | `0x01` | `MPropertyFriendlyName`: "Rope" |
| `PARTICLE_LIGHT_BEHAVIOR_TRAILS` | `2` | `0x02` | `MPropertyFriendlyName`: "Trails" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderStandardLight](/cs2/dumped_data/schema/particles/C_OP_RenderStandardLight) | `m_nCapsuleLightBehavior` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleLightBehaviorChoiceList\_t](/deadlock/dumped_data/schema/particles/ParticleLightBehaviorChoiceList_t) | enum | identical |

