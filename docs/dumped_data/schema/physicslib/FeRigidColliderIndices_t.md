> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeRigidColliderIndices_t"
navbar: dynamic
asidebar: hide
---
# FeRigidColliderIndices\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `10 (0x0A)`
- Size bytes: `10`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nTaperedCapsuleRigidIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nSphereRigidIndex` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nBoxRigidIndex` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nSDFRigidIndex` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | - |
| `m_nCollisionPlaneIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_RigidColliderPriorities` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeRigidColliderIndices\_t](/deadlock/dumped_data/schema/physicslib/FeRigidColliderIndices_t) | class | differs |

