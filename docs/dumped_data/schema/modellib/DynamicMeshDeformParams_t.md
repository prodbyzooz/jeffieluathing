> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DynamicMeshDeformParams_t"
navbar: dynamic
asidebar: hide
---
# DynamicMeshDeformParams\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flTensionCompressScale` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flTensionStretchScale` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_bRecomputeSmoothNormalsAfterAnimation` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_bComputeDynamicMeshTensionAfterAnimation` | [boolean](/cs2/api_reference/lua/base#boolean) | 9 (0x09) | - | - | - |
| `m_bSmoothNormalsAcrossUvSeams` | [boolean](/cs2/api_reference/lua/base#boolean) | 10 (0x0A) | - | - | - |
| `m_bEnableEyeBulgeDeformation` | [boolean](/cs2/api_reference/lua/base#boolean) | 11 (0x0B) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRenderMesh](/cs2/dumped_data/schema/modellib/CRenderMesh) | `m_meshDeformParams` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [DynamicMeshDeformParams\_t](/deadlock/dumped_data/schema/modellib/DynamicMeshDeformParams_t) | class | differs |

