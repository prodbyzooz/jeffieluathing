> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerAnimationState::GroundMoveState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CCSPlayerAnimationState::GroundMoveState\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | - |
| `Idle` | `1` | `0x01` | - |
| `Start` | `2` | `0x02` | - |
| `Move` | `3` | `0x03` | - |
| `TurnOnSpot` | `4` | `0x04` | - |
| `TurnOnSpotLoop` | `5` | `0x05` | - |
| `PlantAndTurn` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerAnimationState](/cs2/dumped_data/schema/server/CCSPlayerAnimationState) | `m_groundMoveState` | server | - |

