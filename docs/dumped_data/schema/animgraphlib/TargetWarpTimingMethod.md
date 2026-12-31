> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TargetWarpTimingMethod"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TargetWarpTimingMethod

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ReachDestinationOnRootMotionEnd` | `0` | `0x00` | `MPropertyFriendlyName`: "Reach destination when root motion ends" |
| `ReachDestinationOnWarpTagEnd` | `1` | `0x01` | `MPropertyFriendlyName`: "Reach destination when warp tag ends" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_eTargetWarpTimingMethod` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [TargetWarpTimingMethod](/deadlock/dumped_data/schema/animgraphlib/TargetWarpTimingMethod) | enum | identical |

