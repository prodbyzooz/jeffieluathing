> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFutureVelocityMetricEvaluator"
navbar: dynamic
asidebar: hide
---
# CFutureVelocityMetricEvaluator

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CMotionMetricEvaluator`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CMotionMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CMotionMetricEvaluator) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flDistance` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flStoppingDistance` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_flTargetSpeed` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_eMode` | [VelocityMetricMode](/cs2/dumped_data/schema/animgraphlib/VelocityMetricMode) | 92 (0x5C) | - | - | - |

## Inherited Fields From CMotionMetricEvaluator

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_means` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_standardDeviations` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_flWeight` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nDimensionStartIndex` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CFutureVelocityMetricEvaluator](/deadlock/dumped_data/schema/animgraphlib/CFutureVelocityMetricEvaluator) | class | differs |

