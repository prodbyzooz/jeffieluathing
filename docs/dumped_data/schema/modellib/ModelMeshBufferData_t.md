> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelMeshBufferData_t"
navbar: dynamic
asidebar: hide
---
# ModelMeshBufferData\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBlockIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nElementCount` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nElementSizeInBytes` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bMeshoptCompressed` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |
| `m_bMeshoptIndexSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 13 (0x0D) | - | - | - |
| `m_nMeshoptMeshletEncodeVersion` | [number](/cs2/api_reference/lua/base#number) | 14 (0x0E) | - | - | - |
| `m_bCompressedZSTD` | [boolean](/cs2/api_reference/lua/base#boolean) | 15 (0x0F) | - | - | - |
| `m_bCreateBufferSRV` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_bCreateBufferUAV` | [boolean](/cs2/api_reference/lua/base#boolean) | 17 (0x11) | - | - | - |
| `m_bCreateRawBuffer` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_bCreatePooledBuffer` | [boolean](/cs2/api_reference/lua/base#boolean) | 19 (0x13) | - | - | - |
| `m_nBufferUsage` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_inputLayoutFields` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RenderInputLayoutField\_t](/cs2/dumped_data/schema/rendersystemdx11/RenderInputLayoutField_t)&gt; | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ModelEmbeddedMesh\_t](/cs2/dumped_data/schema/modellib/ModelEmbeddedMesh_t) | `m_vertexBuffers` | modellib | - |
| [ModelEmbeddedMesh\_t](/cs2/dumped_data/schema/modellib/ModelEmbeddedMesh_t) | `m_indexBuffers` | modellib | - |
| [ModelEmbeddedMesh\_t](/cs2/dumped_data/schema/modellib/ModelEmbeddedMesh_t) | `m_toolsBuffers` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelMeshBufferData\_t](/deadlock/dumped_data/schema/modellib/ModelMeshBufferData_t) | class | differs |

