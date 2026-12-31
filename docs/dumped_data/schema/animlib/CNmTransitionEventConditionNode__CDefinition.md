> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTransitionEventConditionNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTransitionEventConditionNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `CNmBoolValueNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmBoolValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmBoolValueNode::CDefinition) (class)
- [CNmValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmValueNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_requireRuleID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_eventConditionRules` | [CNmBitFlags](/cs2/dumped_data/schema/animlib/CNmBitFlags) | 24 (0x18) | - | - | - |
| `m_nSourceStateNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_ruleCondition` | [NmTransitionRuleCondition\_t](/cs2/dumped_data/schema/animlib/NmTransitionRuleCondition_t) | 30 (0x1E) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmValueNode.CDefinition

No fields.

## Inherited Fields From CNmBoolValueNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTransitionEventConditionNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTransitionEventConditionNode::CDefinition) | class | differs |

