> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmStateNode::TimedEvent_t"
navbar: dynamic
asidebar: hide
---
# CNmStateNode::TimedEvent\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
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
| `m_ID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_flTimeValueSeconds` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_comparisionOperator` | [CNmStateNode.TimedEvent\_t.Comparison\_t](/cs2/dumped_data/schema/animlib/CNmStateNode::TimedEvent_t::Comparison_t) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmStateNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmStateNode::CDefinition) | `m_timedRemainingEvents` | animlib | - |
| [CNmStateNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmStateNode::CDefinition) | `m_timedElapsedEvents` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmStateNode::TimedEvent\_t](/deadlock/dumped_data/schema/animlib/CNmStateNode::TimedEvent_t) | class | differs |

