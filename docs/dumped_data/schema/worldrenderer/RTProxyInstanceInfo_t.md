> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RTProxyInstanceInfo_t"
navbar: dynamic
asidebar: hide
---
# RTProxyInstanceInfo\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `76 (0x4C)`
- Size bytes: `76`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlags` | [RTProxyInstanceFlags\_t](/cs2/dumped_data/schema/worldrenderer/RTProxyInstanceFlags_t) | 0 (0x00) | - | - | - |
| `m_albedoFormat` | [VertexAlbedoFormat\_t](/cs2/dumped_data/schema/modellib/VertexAlbedoFormat_t) | 1 (0x01) | - | - | - |
| `m_emissiveFormat` | [VertexAlbedoFormat\_t](/cs2/dumped_data/schema/modellib/VertexAlbedoFormat_t) | 2 (0x02) | - | - | - |
| `m_nBLASCount` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nBLASIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nVertexAlbedoByteOffset` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_nVertexEmissiveByteOffset` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_fEmissiveFactor` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_mWorldFromLocal` | [matrix3x4\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4_t) | 24 (0x18) | - | - | - |
| `m_vTintColorSRGB` | [Color](/cs2/api_reference/mathlib/color#color-1) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AggregateRTProxySceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateRTProxySceneObject_t) | `m_Instances` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [RTProxyInstanceInfo\_t](/deadlock/dumped_data/schema/scenesystem/RTProxyInstanceInfo_t) | class | differs |

