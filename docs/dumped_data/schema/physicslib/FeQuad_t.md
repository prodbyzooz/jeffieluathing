> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeQuad_t"
navbar: dynamic
asidebar: hide
---
# FeQuad\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `76 (0x4C)`
- Size bytes: `76`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 0 (0x00) | - | - | - |
| `flSlack` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `vShape` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d), 4&gt; | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_Quads` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeQuad\_t](/deadlock/dumped_data/schema/physicslib/FeQuad_t) | class | differs |

