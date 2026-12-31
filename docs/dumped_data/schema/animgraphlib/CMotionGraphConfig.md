> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionGraphConfig"
navbar: dynamic
asidebar: hide
---
# CMotionGraphConfig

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
| `m_paramValues` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 0 (0x00) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nMotionIndex` | [MotionIndex](/cs2/dumped_data/schema/animgraphlib/MotionIndex) | 20 (0x14) | - | - | - |
| `m_nSampleStart` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nSampleCount` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionGraphGroup](/cs2/dumped_data/schema/animgraphlib/CMotionGraphGroup) | `m_motionGraphConfigs` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionGraphConfig](/deadlock/dumped_data/schema/animgraphlib/CMotionGraphConfig) | class | differs |

