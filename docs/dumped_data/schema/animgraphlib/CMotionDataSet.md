> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionDataSet"
navbar: dynamic
asidebar: hide
---
# CMotionDataSet

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_groups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMotionGraphGroup](/cs2/dumped_data/schema/animgraphlib/CMotionGraphGroup)&gt; | 0 (0x00) | - | - | - |
| `m_nDimensionCount` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionMatchingUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMotionMatchingUpdateNode) | `m_dataSet` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionDataSet](/deadlock/dumped_data/schema/animgraphlib/CMotionDataSet) | class | differs |

