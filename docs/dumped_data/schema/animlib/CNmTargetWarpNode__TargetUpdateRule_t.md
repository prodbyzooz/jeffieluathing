> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTargetWarpNode::TargetUpdateRule_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CNmTargetWarpNode::TargetUpdateRule\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | - |
| `Recalculate` | `1` | `0x01` | `MPropertyFriendlyName`: "Recalculate Warped Root Motion" |
| `Offset` | `2` | `0x02` | `MPropertyFriendlyName`: "Offset Warped Root Motion" |
| `RecalculateOrOffset` | `3` | `0x03` | `MPropertyFriendlyName`: "Recalculate Or Offset Warped Root Motion"<br />`MPropertyDescription`: "Will offset the warped root motion if we are pass warp events" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmTargetWarpNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTargetWarpNode::CDefinition) | `m_targetUpdateRule` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTargetWarpNode::TargetUpdateRule\_t](/deadlock/dumped_data/schema/animlib/CNmTargetWarpNode::TargetUpdateRule_t) | enum | identical |

