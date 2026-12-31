> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TrainVelocityType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TrainVelocityType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `TrainVelocity_Instantaneous` | `0` | `0x00` | - |
| `TrainVelocity_LinearBlend` | `1` | `0x01` | - |
| `TrainVelocity_EaseInEaseOut` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncTrackTrain](/cs2/dumped_data/schema/server/CFuncTrackTrain) | `m_eVelocityType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TrainVelocityType\_t](/deadlock/dumped_data/schema/server/TrainVelocityType_t) | enum | identical |

