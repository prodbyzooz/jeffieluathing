> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimationGraphVisualizerSphere"
navbar: dynamic
asidebar: hide
---
# CAnimationGraphVisualizerSphere

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CAnimationGraphVisualizerPrimitiveBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimationGraphVisualizerPrimitiveBase](/cs2/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerPrimitiveBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vWsPosition` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 64 (0x40) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 84 (0x54) | - | - | - |

## Inherited Fields From CAnimationGraphVisualizerPrimitiveBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Type` | [CAnimationGraphVisualizerPrimitiveType](/cs2/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerPrimitiveType) | 8 (0x08) | - | - | - |
| `m_OwningAnimNodePaths` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[AnimNodeID](/cs2/dumped_data/schema/modellib/AnimNodeID), 11&gt; | 12 (0x0C) | - | - | - |
| `m_nOwningAnimNodePathCount` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimationGraphVisualizerSphere](/deadlock/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerSphere) | class | differs |

