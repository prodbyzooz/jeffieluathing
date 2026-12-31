> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MissingParentInheritBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# MissingParentInheritBehavior\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MISSING_PARENT_KILL` | `0` | `0x00` | `MPropertyFriendlyName`: "Kill Particle" |
| `MISSING_PARENT_FIND_NEW` | `1` | `0x01` | `MPropertyFriendlyName`: "Use Next Parent Particle" |
| `MISSING_PARENT_SAME_INDEX` | `2` | `0x02` | `MPropertyFriendlyName`: "Use New Particle at Same Index if Possible" |
| `MISSING_PARENT_DO_NOTHING` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Do Nothing" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_InheritFromParentParticlesV2](/cs2/dumped_data/schema/particles/C_OP_InheritFromParentParticlesV2) | `m_nMissingParentBehavior` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [MissingParentInheritBehavior\_t](/deadlock/dumped_data/schema/particles/MissingParentInheritBehavior_t) | enum | identical |

