> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmIDEventConditionNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmIDEventConditionNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `88 (0x58)`
- Size bytes: `88`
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
| `m_nSourceStateNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_eventConditionRules` | [CNmBitFlags](/cs2/dumped_data/schema/animlib/CNmBitFlags) | 20 (0x14) | - | - | - |
| `m_eventIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 24 (0x18) | - | - | - |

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
| Deadlock | animlib | [CNmIDEventConditionNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmIDEventConditionNode::CDefinition) | class | differs |

