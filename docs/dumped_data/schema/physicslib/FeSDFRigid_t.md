> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeSDFRigid_t"
navbar: dynamic
asidebar: hide
---
# FeSDFRigid\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vLocalMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `vLocalMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `flBounciness` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 30 (0x1E) | - | - | - |
| `nVertexMapIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `m_Distances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 40 (0x28) | - | - | - |
| `m_nWidth` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nHeight` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_nDepth` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FeBuildSDFRigid\_t](/cs2/dumped_data/schema/physicslib/FeBuildSDFRigid_t) | - | physicslib | class |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_SDFRigids` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeSDFRigid\_t](/deadlock/dumped_data/schema/physicslib/FeSDFRigid_t) | class | differs |

