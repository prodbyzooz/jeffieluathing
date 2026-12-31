> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionSearchDB"
navbar: dynamic
asidebar: hide
---
# CMotionSearchDB

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_rootNode` | [CMotionSearchNode](/cs2/dumped_data/schema/animgraphlib/CMotionSearchNode) | 0 (0x00) | - | - | - |
| `m_residualQuantizer` | [CProductQuantizer](/cs2/dumped_data/schema/animgraphlib/CProductQuantizer) | 128 (0x80) | - | - | - |
| `m_codeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MotionDBIndex](/cs2/dumped_data/schema/animgraphlib/MotionDBIndex)&gt; | 160 (0xA0) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionGraphGroup](/cs2/dumped_data/schema/animgraphlib/CMotionGraphGroup) | `m_searchDB` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionSearchDB](/deadlock/dumped_data/schema/animgraphlib/CMotionSearchDB) | class | differs |

