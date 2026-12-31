> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ESceneViewDebugOverlaysListenerDataType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ESceneViewDebugOverlaysListenerDataType\_t

Schema enum in module `scenesystem`.

## Summary

- Kind: `enum`
- Module: `scenesystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `k_ESceneViewDebugOverlaysListenerDataType_Unknown` | `0` | `0x00` | - |
| `k_ESceneViewDebugOverlaysListenerDataType_Sphere` | `1` | `0x01` | - |
| `k_ESceneViewDebugOverlaysListenerDataType_Capsule` | `2` | `0x02` | - |
| `k_ESceneViewDebugOverlaysListenerDataType_BoxAngles` | `3` | `0x03` | - |
| `k_ESceneViewDebugOverlaysListenerDataType_Line` | `4` | `0x04` | - |
| `k_ESceneViewDebugOverlaysListenerDataType_SolidBoxAngles` | `5` | `0x05` | - |
| `k_ESceneViewDebugOverlaysListenerDataType_Text3D` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDebugDrawHistoryData](/cs2/dumped_data/schema/server/CDebugDrawHistoryData) | `m_etype` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [ESceneViewDebugOverlaysListenerDataType\_t](/deadlock/dumped_data/schema/scenesystem/ESceneViewDebugOverlaysListenerDataType_t) | enum | identical |

