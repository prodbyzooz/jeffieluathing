> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeAxialEdgeBend_t"
navbar: dynamic
asidebar: hide
---
# FeAxialEdgeBend\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `te` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `tv` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `flDist` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `flWeight` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 12 (0x0C) | - | - | - |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 6&gt; | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_AxialEdges` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeAxialEdgeBend\_t](/deadlock/dumped_data/schema/physicslib/FeAxialEdgeBend_t) | class | differs |

