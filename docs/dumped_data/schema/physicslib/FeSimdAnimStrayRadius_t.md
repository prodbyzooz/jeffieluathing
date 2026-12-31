> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeSimdAnimStrayRadius_t"
navbar: dynamic
asidebar: hide
---
# FeSimdAnimStrayRadius\_t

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
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray), 2&gt; | 0 (0x00) | - | - | - |
| `flMaxDist` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `flRelaxationFactor` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_SimdAnimStrayRadii` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeSimdAnimStrayRadius\_t](/deadlock/dumped_data/schema/physicslib/FeSimdAnimStrayRadius_t) | class | differs |

