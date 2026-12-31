> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeBoxRigid_t"
navbar: dynamic
asidebar: hide
---
# FeBoxRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `tmFrame2` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 0 (0x00) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `vSize` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 50 (0x32) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FeBuildBoxRigid\_t](/cs2/dumped_data/schema/physicslib/FeBuildBoxRigid_t) | - | physicslib | class |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_BoxRigids` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeBoxRigid\_t](/deadlock/dumped_data/schema/physicslib/FeBoxRigid_t) | class | differs |

