> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeCollisionPlane_t"
navbar: dynamic
asidebar: hide
---
# FeCollisionPlane\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nCtrlParent` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nChildNode` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_Plane` | [RnPlane\_t](/cs2/dumped_data/schema/physicslib/RnPlane_t) | 4 (0x04) | - | - | - |
| `flStrength` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_CollisionPlanes` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeCollisionPlane\_t](/deadlock/dumped_data/schema/physicslib/FeCollisionPlane_t) | class | differs |

