> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDistanceRemainingMetricEvaluator"
navbar: dynamic
asidebar: hide
---
# CDistanceRemainingMetricEvaluator

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `CMotionMetricEvaluator`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CMotionMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CMotionMetricEvaluator) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flMaxDistance` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flMinDistance` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_flStartGoalFilterDistance` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_flMaxGoalOvershootScale` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_bFilterFixedMinDistance` | [boolean](/cs2/api_reference/lua/base#boolean) | 96 (0x60) | - | - | - |
| `m_bFilterGoalDistance` | [boolean](/cs2/api_reference/lua/base#boolean) | 97 (0x61) | - | - | - |
| `m_bFilterGoalOvershoot` | [boolean](/cs2/api_reference/lua/base#boolean) | 98 (0x62) | - | - | - |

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
| Deadlock | animgraphlib | [CDistanceRemainingMetricEvaluator](/deadlock/dumped_data/schema/animgraphlib/CDistanceRemainingMetricEvaluator) | class | differs |

