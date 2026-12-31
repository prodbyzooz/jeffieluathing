> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysics2ShapeDef_t"
navbar: dynamic
asidebar: hide
---
# VPhysics2ShapeDef\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_spheres` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnSphereDesc\_t](/cs2/dumped_data/schema/physicslib/RnSphereDesc_t)&gt; | 0 (0x00) | - | - | - |
| `m_capsules` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnCapsuleDesc\_t](/cs2/dumped_data/schema/physicslib/RnCapsuleDesc_t)&gt; | 16 (0x10) | - | - | - |
| `m_hulls` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnHullDesc\_t](/cs2/dumped_data/schema/physicslib/RnHullDesc_t)&gt; | 32 (0x20) | - | - | - |
| `m_meshes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnMeshDesc\_t](/cs2/dumped_data/schema/physicslib/RnMeshDesc_t)&gt; | 48 (0x30) | - | - | - |
| `m_compounds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnCompoundDesc\_t](/cs2/dumped_data/schema/physicslib/RnCompoundDesc_t)&gt; | 64 (0x40) | - | - | - |
| `m_CollisionAttributeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXBodyPart\_t](/cs2/dumped_data/schema/modellib/VPhysXBodyPart_t) | `m_rnShape` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysics2ShapeDef\_t](/deadlock/dumped_data/schema/modellib/VPhysics2ShapeDef_t) | class | differs |

