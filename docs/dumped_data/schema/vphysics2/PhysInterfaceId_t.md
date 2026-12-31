> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysInterfaceId_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PhysInterfaceId\_t

Schema enum in module `vphysics2`.

## Summary

- Kind: `enum`
- Module: `vphysics2`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PIID_UNKNOWN` | `0` | `0x00` | - |
| `PIID_IPHYSICSBODY` | `1` | `0x01` | - |
| `PIID_IPHYSAGGREGATE` | `2` | `0x02` | - |
| `PIID_IPHYSICSJOINT` | `3` | `0x03` | - |
| `PIID_IPHYSICSMOTIONCONTROLLER` | `4` | `0x04` | - |
| `PIID_IPHYSICSPARTICLEROPE` | `5` | `0x05` | - |
| `PIID_IPHYSICSRAGDOLLCONTROL` | `6` | `0x06` | - |
| `PIID_NUM_TYPES` | `7` | `0x07` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysObjectHeader\_t](/cs2/dumped_data/schema/server/PhysObjectHeader_t) | `type` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [PhysInterfaceId\_t](/deadlock/dumped_data/schema/vphysics2/PhysInterfaceId_t) | enum | identical |

