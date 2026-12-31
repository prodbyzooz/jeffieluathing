> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSceneObjectData::RTProxyDrawDescriptor_t"
navbar: dynamic
asidebar: hide
---
# CSceneObjectData::RTProxyDrawDescriptor\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `360 (0x0168)`
- Size bytes: `360`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_materialGroupToken` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nSrcDrawIndex` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_drawDesc` | [CMaterialDrawDescriptor](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor) | 8 (0x08) | - | - | - |
| `m_mWorldFromLocal` | [matrix3x4\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4_t) | 296 (0x0128) | - | - | - |
| `m_nVertexAlbedoFormat` | [VertexAlbedoFormat\_t](/cs2/dumped_data/schema/modellib/VertexAlbedoFormat_t) | 344 (0x0158) | - | - | - |
| `m_nVertexAlbedoVB` | [number](/cs2/api_reference/lua/base#number) | 345 (0x0159) | - | - | - |
| `m_nVertexAlbedoOffset` | [number](/cs2/api_reference/lua/base#number) | 346 (0x015A) | - | - | - |
| `m_nVertexAlbedoStride` | [number](/cs2/api_reference/lua/base#number) | 348 (0x015C) | - | - | - |
| `m_nVertexEmissiveFormat` | [VertexAlbedoFormat\_t](/cs2/dumped_data/schema/modellib/VertexAlbedoFormat_t) | 350 (0x015E) | - | - | - |
| `m_nVertexEmissiveVB` | [number](/cs2/api_reference/lua/base#number) | 351 (0x015F) | - | - | - |
| `m_nVertexEmissiveOffset` | [number](/cs2/api_reference/lua/base#number) | 352 (0x0160) | - | - | - |
| `m_nVertexEmissiveStride` | [number](/cs2/api_reference/lua/base#number) | 354 (0x0162) | - | - | - |
| `m_fEmissiveFactor` | [number](/cs2/api_reference/lua/base#number) | 356 (0x0164) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSceneObjectData](/cs2/dumped_data/schema/modellib/CSceneObjectData) | `m_rtProxyDrawCalls` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CSceneObjectData::RTProxyDrawDescriptor\_t](/deadlock/dumped_data/schema/modellib/CSceneObjectData::RTProxyDrawDescriptor_t) | class | differs |

