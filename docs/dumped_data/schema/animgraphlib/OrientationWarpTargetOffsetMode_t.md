> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "OrientationWarpTargetOffsetMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# OrientationWarpTargetOffsetMode\_t

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eLiteralValue` | `0` | `0x00` | `MPropertyFriendlyName`: "Literal Value" |
| `eParameter` | `1` | `0x01` | `MPropertyFriendlyName`: "Parameter" |
| `eAnimationMovementHeading` | `2` | `0x02` | `MPropertyFriendlyName`: "Animation Movement Heading" |
| `eAnimationMovementHeadingAtEnd` | `3` | `0x03` | `MPropertyFriendlyName`: "Animation Movement Heading At End" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_eTargetOffsetMode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [OrientationWarpTargetOffsetMode\_t](/deadlock/dumped_data/schema/animgraphlib/OrientationWarpTargetOffsetMode_t) | enum | identical |

