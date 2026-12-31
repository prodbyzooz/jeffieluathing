> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnMesh_t"
navbar: dynamic
asidebar: hide
---
# RnMesh\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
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
| `m_vMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_vMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_Nodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnNode\_t](/cs2/dumped_data/schema/physicslib/RnNode_t)&gt; | 24 (0x18) | - | - | - |
| `m_Vertices` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_Triangles` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnTriangle\_t](/cs2/dumped_data/schema/physicslib/RnTriangle_t)&gt; | 72 (0x48) | - | - | - |
| `m_Wings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnWing\_t](/cs2/dumped_data/schema/physicslib/RnWing_t)&gt; | 96 (0x60) | - | - | - |
| `m_TriangleEdgeFlags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_Materials` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 144 (0x90) | - | - | - |
| `m_vOrthographicAreas` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 168 (0xA8) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_nDebugFlags` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_flSurfaceArea` | [number](/cs2/api_reference/lua/base#number) | 188 (0xBC) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnCompound\_t](/cs2/dumped_data/schema/physicslib/RnCompound_t) | `m_Meshes` | physicslib | - |
| [RnMeshDesc\_t](/cs2/dumped_data/schema/physicslib/RnMeshDesc_t) | `m_Mesh` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnMesh\_t](/deadlock/dumped_data/schema/physicslib/RnMesh_t) | class | differs |

