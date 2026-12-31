> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimUpdateNodeRef"
navbar: dynamic
asidebar: hide
---
# CAnimUpdateNodeRef

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodeIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [BlendItem\_t](/cs2/dumped_data/schema/animgraphlib/BlendItem_t) | `m_pChild` | animgraphlib | - |
| [CBinaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBinaryUpdateNode) | `m_pChild1` | animgraphlib | - |
| [CBinaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBinaryUpdateNode) | `m_pChild2` | animgraphlib | - |
| [CBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlendUpdateNode) | `m_children` | animgraphlib | - |
| [CChoiceUpdateNode](/cs2/dumped_data/schema/animgraphlib/CChoiceUpdateNode) | `m_children` | animgraphlib | - |
| [CSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSelectorUpdateNode) | `m_children` | animgraphlib | - |
| [CStanceOverrideUpdateNode](/cs2/dumped_data/schema/animgraphlib/CStanceOverrideUpdateNode) | `m_pStanceSourceNode` | animgraphlib | - |
| [CStateNodeStateData](/cs2/dumped_data/schema/animgraphlib/CStateNodeStateData) | `m_pChild` | animgraphlib | - |
| [CTargetSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetSelectorUpdateNode) | `m_children` | animgraphlib | - |
| [CUnaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CUnaryUpdateNode) | `m_pChildNode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimUpdateNodeRef](/deadlock/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | class | differs |

