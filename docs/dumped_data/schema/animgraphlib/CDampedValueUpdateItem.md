> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDampedValueUpdateItem"
navbar: dynamic
asidebar: hide
---
# CDampedValueUpdateItem

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 0 (0x00) | - | - | - |
| `m_hParamIn` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 32 (0x20) | - | - | - |
| `m_hParamOut` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 34 (0x22) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDampedValueComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CDampedValueComponentUpdater) | `m_items` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CDampedValueUpdateItem](/deadlock/dumped_data/schema/animgraphlib/CDampedValueUpdateItem) | class | differs |

