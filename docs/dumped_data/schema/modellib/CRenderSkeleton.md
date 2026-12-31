> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRenderSkeleton"
navbar: dynamic
asidebar: hide
---
# CRenderSkeleton

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RenderSkeletonBone\_t](/cs2/dumped_data/schema/modellib/RenderSkeletonBone_t)&gt; | 0 (0x00) | - | - | - |
| `m_boneParents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_nBoneWeightCount` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRenderMesh](/cs2/dumped_data/schema/modellib/CRenderMesh) | `m_skeleton` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CRenderSkeleton](/deadlock/dumped_data/schema/modellib/CRenderSkeleton) | class | differs |

