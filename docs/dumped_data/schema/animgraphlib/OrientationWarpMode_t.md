> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "OrientationWarpMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# OrientationWarpMode\_t

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eInvalid` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `eAngle` | `1` | `0x01` | `MPropertyFriendlyName`: "Angle" |
| `eWorldPosition` | `2` | `0x02` | `MPropertyFriendlyName`: "World Position" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_eMode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [OrientationWarpMode\_t](/deadlock/dumped_data/schema/animgraphlib/OrientationWarpMode_t) | enum | identical |

