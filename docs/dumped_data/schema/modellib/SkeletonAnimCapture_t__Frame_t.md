> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SkeletonAnimCapture_t::Frame_t"
navbar: dynamic
asidebar: hide
---
# SkeletonAnimCapture\_t::Frame\_t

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
| `m_flTime` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_Stamp` | [SkeletonAnimCapture\_t.FrameStamp\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::FrameStamp_t) | 4 (0x04) | - | - | - |
| `m_Transform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 32 (0x20) | - | - | - |
| `m_bTeleport` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_CompositeBones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 72 (0x48) | - | - | - |
| `m_SimStateBones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 96 (0x60) | - | - | - |
| `m_FeModelAnims` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 120 (0x78) | - | - | - |
| `m_FeModelPos` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned)&gt; | 144 (0x90) | - | - | - |
| `m_FlexControllerWeights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 168 (0xA8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SkeletonAnimCapture\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t) | `m_Frames` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [SkeletonAnimCapture\_t::Frame\_t](/deadlock/dumped_data/schema/modellib/SkeletonAnimCapture_t::Frame_t) | class | differs |

