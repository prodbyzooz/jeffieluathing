> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SolidType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SolidType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 9

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SOLID_NONE` | `0` | `0x00` | - |
| `SOLID_BSP` | `1` | `0x01` | - |
| `SOLID_BBOX` | `2` | `0x02` | - |
| `SOLID_OBB` | `3` | `0x03` | - |
| `SOLID_SPHERE` | `4` | `0x04` | - |
| `SOLID_POINT` | `5` | `0x05` | - |
| `SOLID_VPHYSICS` | `6` | `0x06` | - |
| `SOLID_CAPSULE` | `7` | `0x07` | - |
| `SOLID_CYLINDER` | `8` | `0x08` | - |
| `SOLID_LAST` | `9` | `0x09` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCollisionProperty](/cs2/dumped_data/schema/client/CCollisionProperty) | `m_nSolidType` | client | - |
| [CCollisionProperty](/cs2/dumped_data/schema/server/CCollisionProperty) | `m_nSolidType` | server | - |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_eSolidType` | server | - |
| [CFuncRotator](/cs2/dumped_data/schema/server/CFuncRotator) | `m_eSolidType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SolidType\_t](/deadlock/dumped_data/schema/server/SolidType_t) | enum | identical |

