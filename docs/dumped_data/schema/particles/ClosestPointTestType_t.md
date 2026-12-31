> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ClosestPointTestType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ClosestPointTestType\_t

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
| `PARTICLE_CLOSEST_TYPE_BOX` | `0` | `0x00` | `MPropertyFriendlyName`: "Box" |
| `PARTICLE_CLOSEST_TYPE_CAPSULE` | `1` | `0x01` | `MPropertyFriendlyName`: "Capsule" |
| `PARTICLE_CLOSEST_TYPE_HYBRID` | `2` | `0x02` | `MPropertyFriendlyName`: "Hybrid Box/Capsule" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_SetHitboxToClosest](/cs2/dumped_data/schema/particles/C_INIT_SetHitboxToClosest) | `m_nTestType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ClosestPointTestType\_t](/deadlock/dumped_data/schema/particles/ClosestPointTestType_t) | enum | identical |

