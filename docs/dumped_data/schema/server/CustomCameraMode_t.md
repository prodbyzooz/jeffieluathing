> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CustomCameraMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CustomCameraMode\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `CUSTOM_CAMERA_MODE_DISABLED` | `0` | `0x00` | - |
| `CUSTOM_CAMERA_MODE_CONTROLLED` | `1` | `0x01` | - |
| `CUSTOM_CAMERA_MODE_CONTROLLED_POSITION` | `2` | `0x02` | - |
| `CUSTOM_CAMERA_MODE_FOLLOW_POSITION` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSCustomPlayerCamera](/cs2/dumped_data/schema/client/CCSCustomPlayerCamera) | `m_nCameraMode` | client | - |
| [CCSCustomPlayerCamera](/cs2/dumped_data/schema/server/CCSCustomPlayerCamera) | `m_nCameraMode` | server | - |

