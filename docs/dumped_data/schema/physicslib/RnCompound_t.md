> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnCompound_t"
navbar: dynamic
asidebar: hide
---
# RnCompound\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `352 (0x0160)`
- Size bytes: `352`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Tree` | [RnCompoundTree\_t](/cs2/dumped_data/schema/physicslib/RnCompoundTree_t) | 0 (0x00) | - | - | - |
| `m_nHullBaseIndex` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nMeshBaseIndex` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nShapeCount` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_Meshes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnMesh\_t](/cs2/dumped_data/schema/physicslib/RnMesh_t)&gt; | 40 (0x28) | - | - | - |
| `m_Hulls` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnHull\_t](/cs2/dumped_data/schema/physicslib/RnHull_t)&gt; | 240 (0xF0) | - | - | - |
| `m_Capsules` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnCapsule\_t](/cs2/dumped_data/schema/physicslib/RnCapsule_t)&gt; | 256 (0x0100) | - | - | - |
| `m_Spheres` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 272 (0x0110) | - | - | - |
| `m_CompoundMaterialIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 288 (0x0120) | - | - | - |
| `m_Bounds` | [AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t) | 304 (0x0130) | - | - | - |
| `m_vOrthographicAreas` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 328 (0x0148) | - | - | - |
| `m_flSurfaceArea` | [number](/cs2/api_reference/lua/base#number) | 340 (0x0154) | - | - | - |
| `m_flVolume` | [number](/cs2/api_reference/lua/base#number) | 344 (0x0158) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnCompoundDesc\_t](/cs2/dumped_data/schema/physicslib/RnCompoundDesc_t) | `m_Compound` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnCompound\_t](/deadlock/dumped_data/schema/physicslib/RnCompound_t) | class | differs |

