> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeRodConstraint_t"
navbar: dynamic
asidebar: hide
---
# FeRodConstraint\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 0 (0x00) | - | - | - |
| `flMaxDist` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `flMinDist` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `flWeight0` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `flRelaxationFactor` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_Rods` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeRodConstraint\_t](/deadlock/dumped_data/schema/physicslib/FeRodConstraint_t) | class | differs |

