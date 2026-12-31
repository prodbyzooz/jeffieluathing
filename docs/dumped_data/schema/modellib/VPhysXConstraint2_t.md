> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXConstraint2_t"
navbar: dynamic
asidebar: hide
---
# VPhysXConstraint2\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nParent` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nChild` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | - |
| `m_params` | [VPhysXConstraintParams\_t](/cs2/dumped_data/schema/modellib/VPhysXConstraintParams_t) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXAggregateData\_t](/cs2/dumped_data/schema/modellib/VPhysXAggregateData_t) | `m_constraints2` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXConstraint2\_t](/deadlock/dumped_data/schema/modellib/VPhysXConstraint2_t) | class | differs |

