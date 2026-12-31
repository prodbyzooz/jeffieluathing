> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VelocityMetricMode"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VelocityMetricMode

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DirectionOnly` | `0` | `0x00` | `MPropertyFriendlyName`: "Direction Only" |
| `MagnitudeOnly` | `1` | `0x01` | `MPropertyFriendlyName`: "Magnitude Only" |
| `DirectionAndMagnitude` | `2` | `0x02` | `MPropertyFriendlyName`: "Direction and Magnitude" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFutureVelocityMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CFutureVelocityMetricEvaluator) | `m_eMode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [VelocityMetricMode](/deadlock/dumped_data/schema/animgraphlib/VelocityMetricMode) | enum | identical |

