> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionGraphGroup"
navbar: dynamic
asidebar: hide
---
# CMotionGraphGroup

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `264 (0x0108)`
- Size bytes: `264`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_searchDB` | [CMotionSearchDB](/cs2/dumped_data/schema/animgraphlib/CMotionSearchDB) | 0 (0x00) | - | - | - |
| `m_motionGraphs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 184 (0xB8) | - | - | - |
| `m_motionGraphConfigs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMotionGraphConfig](/cs2/dumped_data/schema/animgraphlib/CMotionGraphConfig)&gt; | 208 (0xD0) | - | - | - |
| `m_sampleToConfig` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 232 (0xE8) | - | - | - |
| `m_hIsActiveScript` | [AnimScriptHandle](/cs2/dumped_data/schema/modellib/AnimScriptHandle) | 256 (0x0100) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionDataSet](/cs2/dumped_data/schema/animgraphlib/CMotionDataSet) | `m_groups` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionGraphGroup](/deadlock/dumped_data/schema/animgraphlib/CMotionGraphGroup) | class | differs |

