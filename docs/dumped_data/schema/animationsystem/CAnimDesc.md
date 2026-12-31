> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimDesc"
navbar: dynamic
asidebar: hide
---
# CAnimDesc

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `464 (0x01D0)`
- Size bytes: `464`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_flags` | [CAnimDesc\_Flag](/cs2/dumped_data/schema/animationsystem/CAnimDesc_Flag) | 16 (0x10) | - | - | - |
| `fps` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_Data` | [CAnimEncodedFrames](/cs2/dumped_data/schema/animationsystem/CAnimEncodedFrames) | 32 (0x20) | - | - | `MKV3TransferName`: "m\_pData" |
| `m_movementArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimMovement](/cs2/dumped_data/schema/animationsystem/CAnimMovement)&gt; | 248 (0xF8) | - | - | - |
| `m_xInitialOffset` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 272 (0x0110) | - | - | - |
| `m_eventArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimEventDefinition](/cs2/dumped_data/schema/animationsystem/CAnimEventDefinition)&gt; | 304 (0x0130) | - | - | - |
| `m_activityArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimActivity](/cs2/dumped_data/schema/animationsystem/CAnimActivity)&gt; | 328 (0x0148) | - | - | - |
| `m_hierarchyArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimLocalHierarchy](/cs2/dumped_data/schema/animationsystem/CAnimLocalHierarchy)&gt; | 352 (0x0160) | - | - | - |
| `framestalltime` | [number](/cs2/api_reference/lua/base#number) | 376 (0x0178) | - | - | - |
| `m_vecRootMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 380 (0x017C) | - | - | - |
| `m_vecRootMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 392 (0x0188) | - | - | - |
| `m_vecBoneWorldMin` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 408 (0x0198) | - | - | - |
| `m_vecBoneWorldMax` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 432 (0x01B0) | - | - | - |
| `m_sequenceParams` | [CAnimSequenceParams](/cs2/dumped_data/schema/animationsystem/CAnimSequenceParams) | 456 (0x01C8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimData](/cs2/dumped_data/schema/animationsystem/CAnimData) | `m_animArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimDesc](/deadlock/dumped_data/schema/animationsystem/CAnimDesc) | class | differs |

