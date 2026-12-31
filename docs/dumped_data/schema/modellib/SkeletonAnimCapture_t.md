> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SkeletonAnimCapture_t"
navbar: dynamic
asidebar: hide
---
# SkeletonAnimCapture\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `192 (0xC0)`
- Size bytes: `192`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEntIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 0 (0x00) | - | - | - |
| `m_nEntParent` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 4 (0x04) | - | - | - |
| `m_ImportedCollision` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Entity](/cs2/api_reference/engine/entity#entity-1)&gt; | 8 (0x08) | - | - | - |
| `m_ModelName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_CaptureName` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_ModelBindPose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SkeletonAnimCapture\_t.Bone\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::Bone_t)&gt; | 48 (0x30) | - | - | - |
| `m_FeModelInitPose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SkeletonAnimCapture\_t.Bone\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::Bone_t)&gt; | 72 (0x48) | - | - | - |
| `m_nFlexControllers` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_bPredicted` | [boolean](/cs2/api_reference/lua/base#boolean) | 100 (0x64) | - | - | - |
| `m_Frames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SkeletonAnimCapture\_t.Frame\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::Frame_t)&gt; | 168 (0xA8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SkeletonAnimCapture\_t.Frame\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::Frame_t) | `m_Stamp` | modellib | - |
| [SkeletonDemoDb\_t](/cs2/dumped_data/schema/modellib/SkeletonDemoDb_t) | `m_AnimCaptures` | modellib | - |
| [SkeletonDemoDb\_t](/cs2/dumped_data/schema/modellib/SkeletonDemoDb_t) | `m_CameraTrack` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [SkeletonAnimCapture\_t](/deadlock/dumped_data/schema/modellib/SkeletonAnimCapture_t) | class | differs |

