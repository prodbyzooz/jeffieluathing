> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SurroundingBoundsType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SurroundingBoundsType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `USE_OBB_COLLISION_BOUNDS` | `0` | `0x00` | - |
| `USE_BEST_COLLISION_BOUNDS` | `1` | `0x01` | - |
| `USE_HITBOXES` | `2` | `0x02` | - |
| `USE_SPECIFIED_BOUNDS` | `3` | `0x03` | - |
| `SURROUNDING_TYPE_BIT_COUNT` | `3` | `0x03` | - |
| `USE_GAME_CODE` | `4` | `0x04` | - |
| `USE_ROTATION_EXPANDED_BOUNDS` | `5` | `0x05` | - |
| `USE_ROTATION_EXPANDED_ORIENTED_BOUNDS` | `6` | `0x06` | - |
| `USE_COLLISION_BOUNDS_NEVER_VPHYSICS` | `7` | `0x07` | - |
| `USE_ROTATION_EXPANDED_SEQUENCE_BOUNDS` | `8` | `0x08` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCollisionProperty](/cs2/dumped_data/schema/client/CCollisionProperty) | `m_nSurroundType` | client | - |
| [CCollisionProperty](/cs2/dumped_data/schema/server/CCollisionProperty) | `m_nSurroundType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SurroundingBoundsType\_t](/deadlock/dumped_data/schema/server/SurroundingBoundsType_t) | enum | identical |

