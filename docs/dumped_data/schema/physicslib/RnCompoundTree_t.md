> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnCompoundTree_t"
navbar: dynamic
asidebar: hide
---
# RnCompoundTree\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Nodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnCompoundTreeNode\_t](/cs2/dumped_data/schema/physicslib/RnCompoundTreeNode_t)&gt; | 0 (0x00) | - | - | - |
| `m_nStartIterationIndex` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnCompound\_t](/cs2/dumped_data/schema/physicslib/RnCompound_t) | `m_Tree` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnCompoundTree\_t](/deadlock/dumped_data/schema/physicslib/RnCompoundTree_t) | class | differs |

