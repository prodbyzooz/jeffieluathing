> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPathMetricEvaluator"
navbar: dynamic
asidebar: hide
---
# CPathMetricEvaluator

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `CMotionMetricEvaluator`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CMotionMetricEvaluator](/cs2/dumped_data/schema/animgraphlib/CMotionMetricEvaluator) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pathTimeSamples` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 80 (0x50) | - | - | - |
| `m_flDistance` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_bExtrapolateMovement` | [boolean](/cs2/api_reference/lua/base#boolean) | 108 (0x6C) | - | - | - |
| `m_flMinExtrapolationSpeed` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |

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
| Deadlock | animgraphlib | [CPathMetricEvaluator](/deadlock/dumped_data/schema/animgraphlib/CPathMetricEvaluator) | class | differs |

