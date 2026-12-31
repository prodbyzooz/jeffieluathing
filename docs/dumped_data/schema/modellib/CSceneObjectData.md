> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSceneObjectData"
navbar: dynamic
asidebar: hide
---
# CSceneObjectData

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vMinBounds` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_vMaxBounds` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_drawCalls` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMaterialDrawDescriptor](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor)&gt; | 24 (0x18) | - | - | - |
| `m_drawBounds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t)&gt; | 40 (0x28) | - | - | - |
| `m_meshlets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMeshletDescriptor](/cs2/dumped_data/schema/modellib/CMeshletDescriptor)&gt; | 56 (0x38) | - | - | - |
| `m_rtProxyDrawCalls` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSceneObjectData.RTProxyDrawDescriptor\_t](/cs2/dumped_data/schema/modellib/CSceneObjectData::RTProxyDrawDescriptor_t)&gt; | 72 (0x48) | - | - | - |
| `m_vTintColor` | [Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d) | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRenderMesh](/cs2/dumped_data/schema/modellib/CRenderMesh) | `m_sceneObjects` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CSceneObjectData](/deadlock/dumped_data/schema/modellib/CSceneObjectData) | class | differs |

