> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmRootMotionData"
navbar: dynamic
asidebar: hide
---
# CNmRootMotionData

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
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
| `m_transforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 0 (0x00) | - | - | - |
| `m_nNumFrames` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flAverageLinearVelocity` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flAverageAngularVelocityRadians` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_totalDelta` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmClip](/cs2/dumped_data/schema/animlib/CNmClip) | `m_rootMotion` | animlib | - |
| [CNmOrientationWarpNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmOrientationWarpNode::CDefinition) | `m_samplingMode` | animlib | - |
| [CNmTargetWarpNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTargetWarpNode::CDefinition) | `m_samplingMode` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmRootMotionData](/deadlock/dumped_data/schema/animlib/CNmRootMotionData) | class | differs |

