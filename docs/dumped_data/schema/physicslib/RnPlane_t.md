> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnPlane_t"
navbar: dynamic
asidebar: hide
---
# RnPlane\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_flOffset` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRegionSVM](/cs2/dumped_data/schema/physicslib/CRegionSVM) | `m_Planes` | physicslib | - |
| [FeCollisionPlane\_t](/cs2/dumped_data/schema/physicslib/FeCollisionPlane_t) | `m_Plane` | physicslib | - |
| [RnHull\_t](/cs2/dumped_data/schema/physicslib/RnHull_t) | `m_FacePlanes` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnPlane\_t](/deadlock/dumped_data/schema/physicslib/RnPlane_t) | class | differs |

