> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionSearchNode"
navbar: dynamic
asidebar: hide
---
# CMotionSearchNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMotionSearchNode](/cs2/dumped_data/schema/animgraphlib/CMotionSearchNode)&gt; | 0 (0x00) | - | - | - |
| `m_quantizer` | [CVectorQuantizer](/cs2/dumped_data/schema/animgraphlib/CVectorQuantizer) | 24 (0x18) | - | - | - |
| `m_sampleCodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&gt; | 56 (0x38) | - | - | - |
| `m_sampleIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&gt; | 80 (0x50) | - | - | - |
| `m_selectableSamples` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMotionSearchDB](/cs2/dumped_data/schema/animgraphlib/CMotionSearchDB) | `m_rootNode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionSearchNode](/deadlock/dumped_data/schema/animgraphlib/CMotionSearchNode) | class | differs |

