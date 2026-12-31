> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeTaperedCapsuleRigid_t"
navbar: dynamic
asidebar: hide
---
# FeTaperedCapsuleRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vSphere` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.View](/cs2/api_reference/engine/value#valueview), 2&gt; | 0 (0x00) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 38 (0x26) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FeBuildTaperedCapsuleRigid\_t](/cs2/dumped_data/schema/physicslib/FeBuildTaperedCapsuleRigid_t) | - | physicslib | class |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_TaperedCapsuleRigids` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeTaperedCapsuleRigid\_t](/deadlock/dumped_data/schema/physicslib/FeTaperedCapsuleRigid_t) | class | differs |

