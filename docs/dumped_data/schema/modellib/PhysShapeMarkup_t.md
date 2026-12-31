> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysShapeMarkup_t"
navbar: dynamic
asidebar: hide
---
# PhysShapeMarkup\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBodyInAggregate` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nShapeInBody` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_sHitGroup` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXAggregateData\_t](/cs2/dumped_data/schema/modellib/VPhysXAggregateData_t) | `m_shapeMarkups` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [PhysShapeMarkup\_t](/deadlock/dumped_data/schema/modellib/PhysShapeMarkup_t) | class | differs |

