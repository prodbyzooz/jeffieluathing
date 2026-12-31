> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TrainOrientationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TrainOrientationType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `TrainOrientation_Fixed` | `0` | `0x00` | - |
| `TrainOrientation_AtPathTracks` | `1` | `0x01` | - |
| `TrainOrientation_LinearBlend` | `2` | `0x02` | - |
| `TrainOrientation_EaseInEaseOut` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncTrackTrain](/cs2/dumped_data/schema/server/CFuncTrackTrain) | `m_eOrientationType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TrainOrientationType\_t](/deadlock/dumped_data/schema/server/TrainOrientationType_t) | enum | identical |

