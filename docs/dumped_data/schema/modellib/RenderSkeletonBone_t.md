> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderSkeletonBone_t"
navbar: dynamic
asidebar: hide
---
# RenderSkeletonBone\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_boneName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_parentName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_invBindPose` | [matrix3x4\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4_t) | 16 (0x10) | - | - | - |
| `m_bbox` | [SkeletonBoneBounds\_t](/cs2/dumped_data/schema/modellib/SkeletonBoneBounds_t) | 64 (0x40) | - | - | - |
| `m_flSphereRadius` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRenderSkeleton](/cs2/dumped_data/schema/modellib/CRenderSkeleton) | `m_bones` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [RenderSkeletonBone\_t](/deadlock/dumped_data/schema/modellib/RenderSkeletonBone_t) | class | differs |

