> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NPCPhysicsHullType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NPCPhysicsHullType\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eInvalid` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `eGroundCapsule` | `1` | `0x01` | `MPropertyFriendlyName`: "Capsule - Ground" |
| `eCenteredCapsule` | `2` | `0x02` | `MPropertyFriendlyName`: "Capsule - Centered" |
| `eGenericCapsule` | `3` | `0x03` | `MPropertyFriendlyName`: "Capsule - Generic" |
| `eGroundBox` | `4` | `0x04` | `MPropertyFriendlyName`: "Box - Ground" |
| `eGroundCylinder` | `5` | `0x05` | `MPropertyFriendlyName`: "Cylinder - Ground (SLOW PERF)" |
| `eCenteredCylinder` | `6` | `0x06` | `MPropertyFriendlyName`: "Cylinder - Centered (SLOW PERF)" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNPCPhysicsHull](/cs2/dumped_data/schema/modellib/CNPCPhysicsHull) | `m_eType` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [NPCPhysicsHullType\_t](/deadlock/dumped_data/schema/modellib/NPCPhysicsHullType_t) | enum | identical |

