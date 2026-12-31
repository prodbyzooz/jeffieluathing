> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimationGraphVisualizerPie"
navbar: dynamic
asidebar: hide
---
# CAnimationGraphVisualizerPie

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CAnimationGraphVisualizerPrimitiveBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimationGraphVisualizerPrimitiveBase](/cs2/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerPrimitiveBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vWsCenter` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 64 (0x40) | - | - | - |
| `m_vWsStart` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 80 (0x50) | - | - | - |
| `m_vWsEnd` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 96 (0x60) | - | - | - |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 112 (0x70) | - | - | - |

## Inherited Fields From CAnimationGraphVisualizerPrimitiveBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Type` | [CAnimationGraphVisualizerPrimitiveType](/cs2/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerPrimitiveType) | 8 (0x08) | - | - | - |
| `m_OwningAnimNodePaths` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[AnimNodeID](/cs2/dumped_data/schema/modellib/AnimNodeID), 11&gt; | 12 (0x0C) | - | - | - |
| `m_nOwningAnimNodePathCount` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimationGraphVisualizerPie](/deadlock/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerPie) | class | differs |

