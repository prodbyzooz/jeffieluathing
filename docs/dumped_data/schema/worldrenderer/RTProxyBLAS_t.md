> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RTProxyBLAS_t"
navbar: dynamic
asidebar: hide
---
# RTProxyBLAS\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `68 (0x44)`
- Size bytes: `68`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFirstIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nIndexCount` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nVBByteOffset` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nBaseVertex` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_nVertexCount` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_albedoFormat` | [VertexAlbedoFormat\_t](/cs2/dumped_data/schema/modellib/VertexAlbedoFormat_t) | 18 (0x12) | - | - | - |
| `m_boundLs` | [AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t) | 20 (0x14) | - | - | - |
| `m_vVertexOriginLs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |
| `m_vVertexExtentLs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AggregateRTProxySceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateRTProxySceneObject_t) | `m_BLASes` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [RTProxyBLAS\_t](/deadlock/dumped_data/schema/scenesystem/RTProxyBLAS_t) | class | differs |

