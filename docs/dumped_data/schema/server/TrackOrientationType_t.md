> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TrackOrientationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TrackOrientationType\_t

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
| `TrackOrientation_Fixed` | `0` | `0x00` | - |
| `TrackOrientation_FacePath` | `1` | `0x01` | - |
| `TrackOrientation_FacePathAngles` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPathTrack](/cs2/dumped_data/schema/server/CPathTrack) | `m_eOrientationType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TrackOrientationType\_t](/deadlock/dumped_data/schema/server/TrackOrientationType_t) | enum | identical |

