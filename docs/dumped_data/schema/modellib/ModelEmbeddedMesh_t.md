> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelEmbeddedMesh_t"
navbar: dynamic
asidebar: hide
---
# ModelEmbeddedMesh\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nMeshIndex` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nDataBlock` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nMorphBlock` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_vertexBuffers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelMeshBufferData\_t](/cs2/dumped_data/schema/modellib/ModelMeshBufferData_t)&gt; | 32 (0x20) | - | - | - |
| `m_indexBuffers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelMeshBufferData\_t](/cs2/dumped_data/schema/modellib/ModelMeshBufferData_t)&gt; | 56 (0x38) | - | - | - |
| `m_toolsBuffers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelMeshBufferData\_t](/cs2/dumped_data/schema/modellib/ModelMeshBufferData_t)&gt; | 80 (0x50) | - | - | - |
| `m_nVBIBBlock` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_nToolsVBBlock` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelEmbeddedMesh\_t](/deadlock/dumped_data/schema/modellib/ModelEmbeddedMesh_t) | class | differs |

