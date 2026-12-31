> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMeshletDescriptor"
navbar: dynamic
asidebar: hide
---
# CMeshletDescriptor

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_PackedAABB` | [PackedAABB\_t](/cs2/dumped_data/schema/mathlib_extended/PackedAABB_t) | 0 (0x00) | - | - | - |
| `m_CullingData` | [CDrawCullingData](/cs2/dumped_data/schema/modellib/CDrawCullingData) | 8 (0x08) | - | - | - |
| `m_nVertexOffset` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_nTriangleOffset` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nVertexCount` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nTriangleCount` | [number](/cs2/api_reference/lua/base#number) | 21 (0x15) | - | - | - |
| `m_nBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSceneObjectData](/cs2/dumped_data/schema/modellib/CSceneObjectData) | `m_meshlets` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMeshletDescriptor](/deadlock/dumped_data/schema/modellib/CMeshletDescriptor) | class | differs |

