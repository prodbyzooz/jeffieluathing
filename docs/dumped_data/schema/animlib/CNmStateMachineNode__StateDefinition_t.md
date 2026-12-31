> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmStateMachineNode::StateDefinition_t"
navbar: dynamic
asidebar: hide
---
# CNmStateMachineNode::StateDefinition\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nStateNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nEntryConditionNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_transitionDefinitions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmStateMachineNode.TransitionDefinition\_t](/cs2/dumped_data/schema/animlib/CNmStateMachineNode::TransitionDefinition_t)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmStateMachineNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmStateMachineNode::CDefinition) | `m_stateDefinitions` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmStateMachineNode::StateDefinition\_t](/deadlock/dumped_data/schema/animlib/CNmStateMachineNode::StateDefinition_t) | class | differs |

