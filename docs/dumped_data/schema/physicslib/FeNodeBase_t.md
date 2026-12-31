> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeNodeBase_t"
navbar: dynamic
asidebar: hide
---
# FeNodeBase\_t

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
| `nNode` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nDummy` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 2 (0x02) | - | - | - |
| `nNodeX0` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `nNodeX1` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |
| `nNodeY0` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `nNodeY1` | [number](/cs2/api_reference/lua/base#number) | 14 (0x0E) | - | - | - |
| `qAdjust` | [QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_NodeBases` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeNodeBase\_t](/deadlock/dumped_data/schema/physicslib/FeNodeBase_t) | class | differs |

