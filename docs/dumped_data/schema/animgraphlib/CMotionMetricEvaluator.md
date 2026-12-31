> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionMetricEvaluator"
navbar: dynamic
asidebar: hide
---
# CMotionMetricEvaluator

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_means` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_standardDeviations` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_flWeight` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nDimensionStartIndex` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBlockSelectionMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CBlockSelectionMetricEvaluator) | - | animgraphlib | class |
| [CBonePositionMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CBonePositionMetricEvaluator) | - | animgraphlib | class |
| [CBoneVelocityMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CBoneVelocityMetricEvaluator) | - | animgraphlib | class |
| [CCurrentRotationVelocityMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CCurrentRotationVelocityMetricEvaluator) | - | animgraphlib | class |
| [CCurrentVelocityMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CCurrentVelocityMetricEvaluator) | - | animgraphlib | class |
| [CDistanceRemainingMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CDistanceRemainingMetricEvaluator) | - | animgraphlib | class |
| [CFootCycleMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CFootCycleMetricEvaluator) | - | animgraphlib | class |
| [CFootPositionMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CFootPositionMetricEvaluator) | - | animgraphlib | class |
| [CFutureFacingMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CFutureFacingMetricEvaluator) | - | animgraphlib | class |
| [CFutureVelocityMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CFutureVelocityMetricEvaluator) | - | animgraphlib | class |
| [CPathMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CPathMetricEvaluator) | - | animgraphlib | class |
| [CStepsRemainingMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CStepsRemainingMetricEvaluator) | - | animgraphlib | class |
| [CTimeRemainingMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CTimeRemainingMetricEvaluator) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionMetricEvaluator](/deadlock/dumped_data/schema/animgraphlib/CMotionMetricEvaluator) | class | differs |

