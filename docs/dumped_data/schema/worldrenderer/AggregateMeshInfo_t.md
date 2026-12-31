> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AggregateMeshInfo_t"
navbar: dynamic
asidebar: hide
---
# AggregateMeshInfo\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `44 (0x2C)`
- Size bytes: `44`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nVisClusterMemberOffset` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nVisClusterMemberCount` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_bHasTransform` | [boolean](/cs2/api_reference/lua/base#boolean) | 5 (0x05) | - | - | - |
| `m_nLODGroupMask` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | - |
| `m_nDrawCallIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nLODSetupIndex` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |
| `m_vTintColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 12 (0x0C) | - | - | - |
| `m_objectFlags` | [ObjectTypeFlags\_t](/cs2/dumped_data/schema/worldrenderer/ObjectTypeFlags_t) | 16 (0x10) | - | - | - |
| `m_nLightProbeVolumePrecomputedHandshake` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nInstanceStreamOffset` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nVertexAlbedoStreamOffset` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nVertexEmissiveStreamOffset` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_instanceStreams` | [AggregateInstanceStream\_t](/cs2/dumped_data/schema/worldrenderer/AggregateInstanceStream_t) | 36 (0x24) | - | - | - |
| `m_fEmissiveFactor` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AggregateSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateSceneObject_t) | `m_aggregateMeshes` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [AggregateMeshInfo\_t](/deadlock/dumped_data/schema/scenesystem/AggregateMeshInfo_t) | class | differs |

