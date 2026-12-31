> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BBoxVolumeType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BBoxVolumeType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `BBOX_VOLUME` | `0` | `0x00` | `MPropertyFriendlyName`: "Bounding Box Volume" |
| `BBOX_DIMENSIONS` | `1` | `0x01` | `MPropertyFriendlyName`: "Bounding Box Dimensions" |
| `BBOX_MINS_MAXS` | `2` | `0x02` | `MPropertyFriendlyName`: "Bounding Box Mins/Maxs" |
| `BBOX_RADIUS` | `3` | `0x03` | `MPropertyFriendlyName`: "Bounding Box Radius" |
| `BBOX_SURFACE_AREA` | `4` | `0x04` | `MPropertyFriendlyName`: "Bounding Surface Area" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RemapModelVolumetoCP](/cs2/dumped_data/schema/particles/C_OP_RemapModelVolumetoCP) | `m_nBBoxType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [BBoxVolumeType\_t](/deadlock/dumped_data/schema/particles/BBoxVolumeType_t) | enum | identical |

