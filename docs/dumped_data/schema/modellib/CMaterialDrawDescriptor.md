> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMaterialDrawDescriptor"
navbar: dynamic
asidebar: hide
---
# CMaterialDrawDescriptor

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `288 (0x0120)`
- Size bytes: `288`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flUvDensity` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_vTintColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4 (0x04) | - | - | - |
| `m_flAlpha` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nNumMeshlets` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nFirstMeshlet` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nAppliedIndexOffset` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nEmissivePrimitiveCount` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nDepthVertexBufferIndex` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_nMeshletPackedIVBIndex` | [number](/cs2/api_reference/lua/base#number) | 45 (0x2D) | - | - | - |
| `m_rigidMeshParts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMaterialDrawDescriptor.RigidMeshPart\_t](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor::RigidMeshPart_t)&gt; | 48 (0x30) | - | - | - |
| `m_rootBvhNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 64 (0x40) | - | - | - |
| `m_nPrimitiveType` | [RenderPrimitiveType\_t](/cs2/dumped_data/schema/rendersystemdx11/RenderPrimitiveType_t) | 80 (0x50) | - | - | - |
| `m_nBaseVertex` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_nVertexCount` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_nStartIndex` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_nIndexCount` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_indexBuffer` | [CRenderBufferBinding](/cs2/dumped_data/schema/modellib/CRenderBufferBinding) | 200 (0xC8) | - | - | - |
| `m_meshletPackedIVB` | [CRenderBufferBinding](/cs2/dumped_data/schema/modellib/CRenderBufferBinding) | 232 (0xE8) | - | - | - |
| `m_material` | [value.View](/cs2/api_reference/engine/value#valueview) | 280 (0x0118) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSceneObjectData](/cs2/dumped_data/schema/modellib/CSceneObjectData) | `m_drawCalls` | modellib | - |
| [CSceneObjectData.RTProxyDrawDescriptor\_t](/cs2/dumped_data/schema/modellib/CSceneObjectData::RTProxyDrawDescriptor_t) | `m_drawDesc` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMaterialDrawDescriptor](/deadlock/dumped_data/schema/modellib/CMaterialDrawDescriptor) | class | differs |

