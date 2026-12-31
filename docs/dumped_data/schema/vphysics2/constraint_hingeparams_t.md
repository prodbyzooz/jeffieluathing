> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "constraint_hingeparams_t"
navbar: dynamic
asidebar: hide
---
# constraint\_hingeparams\_t

Schema class in module `vphysics2`.

## Summary

- Kind: `class`
- Module: `vphysics2`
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
| `worldPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `worldAxisDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `hingeAxis` | [constraint\_axislimit\_t](/cs2/dumped_data/schema/vphysics2/constraint_axislimit_t) | 24 (0x18) | - | - | `MNotSaved` |
| `constraint` | [constraint\_breakableparams\_t](/cs2/dumped_data/schema/vphysics2/constraint_breakableparams_t) | 40 (0x28) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysHinge](/cs2/dumped_data/schema/server/CPhysHinge) | `m_hinge` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [constraint\_hingeparams\_t](/deadlock/dumped_data/schema/vphysics2/constraint_hingeparams_t) | class | differs |

