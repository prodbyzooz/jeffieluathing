> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeTri_t"
navbar: dynamic
asidebar: hide
---
# FeTri\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 0 (0x00) | - | - | - |
| `w1` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `w2` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `v1x` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `v2` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_Tris` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeTri\_t](/deadlock/dumped_data/schema/physicslib/FeTri_t) | class | differs |

