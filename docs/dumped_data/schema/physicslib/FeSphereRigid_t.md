> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeSphereRigid_t"
navbar: dynamic
asidebar: hide
---
# FeSphereRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vSphere` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FeBuildSphereRigid\_t](/cs2/dumped_data/schema/physicslib/FeBuildSphereRigid_t) | - | physicslib | class |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_SphereRigids` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeSphereRigid\_t](/deadlock/dumped_data/schema/physicslib/FeSphereRigid_t) | class | differs |

