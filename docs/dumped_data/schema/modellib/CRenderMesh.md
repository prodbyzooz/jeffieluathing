> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRenderMesh"
navbar: dynamic
asidebar: hide
---
# CRenderMesh

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `568 (0x0238)`
- Size bytes: `568`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sceneObjects` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSceneObjectData](/cs2/dumped_data/schema/modellib/CSceneObjectData)&gt; | 16 (0x10) | - | - | - |
| `m_constraints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CBaseConstraint](/cs2/dumped_data/schema/modellib/CBaseConstraint)&gt; | 208 (0xD0) | - | - | - |
| `m_skeleton` | [CRenderSkeleton](/cs2/dumped_data/schema/modellib/CRenderSkeleton) | 224 (0xE0) | - | - | - |
| `m_bUseUV2ForCharting` | [boolean](/cs2/api_reference/lua/base#boolean) | 504 (0x01F8) | - | - | - |
| `m_bEmbeddedMapMesh` | [boolean](/cs2/api_reference/lua/base#boolean) | 505 (0x01F9) | - | - | - |
| `m_meshDeformParams` | [DynamicMeshDeformParams\_t](/cs2/dumped_data/schema/modellib/DynamicMeshDeformParams_t) | 544 (0x0220) | - | - | - |
| `m_pGroomData` | [CRenderGroom](/cs2/dumped_data/schema/modellib/CRenderGroom)? | 560 (0x0230) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CRenderMesh](/deadlock/dumped_data/schema/modellib/CRenderMesh) | class | differs |

