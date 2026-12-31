> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SkeletonAnimCapture_t::Bone_t"
navbar: dynamic
asidebar: hide
---
# SkeletonAnimCapture\_t::Bone\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_BindPose` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 16 (0x10) | - | - | - |
| `m_nParent` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SkeletonAnimCapture\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t) | `m_ModelBindPose` | modellib | - |
| [SkeletonAnimCapture\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t) | `m_FeModelInitPose` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [SkeletonAnimCapture\_t::Bone\_t](/deadlock/dumped_data/schema/modellib/SkeletonAnimCapture_t::Bone_t) | class | differs |

