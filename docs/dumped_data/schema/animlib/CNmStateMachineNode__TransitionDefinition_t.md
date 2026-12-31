> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmStateMachineNode::TransitionDefinition_t"
navbar: dynamic
asidebar: hide
---
# CNmStateMachineNode::TransitionDefinition\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nTargetStateIdx` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nConditionNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nTransitionNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_bCanBeForced` | [boolean](/cs2/api_reference/lua/base#boolean) | 6 (0x06) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmStateMachineNode.StateDefinition\_t](/cs2/dumped_data/schema/animlib/CNmStateMachineNode::StateDefinition_t) | `m_transitionDefinitions` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmStateMachineNode::TransitionDefinition\_t](/deadlock/dumped_data/schema/animlib/CNmStateMachineNode::TransitionDefinition_t) | class | differs |

