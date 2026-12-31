> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTimeConditionNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTimeConditionNode::CDefinition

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
| `m_sourceStateNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nInputValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_flComparand` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_type` | [CNmTimeConditionNode.ComparisonType\_t](/cs2/dumped_data/schema/animlib/CNmTimeConditionNode::ComparisonType_t) | 24 (0x18) | - | - | - |
| `m_operator` | [CNmTimeConditionNode.Operator\_t](/cs2/dumped_data/schema/animlib/CNmTimeConditionNode::Operator_t) | 25 (0x19) | - | - | - |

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
| Deadlock | animlib | [CNmTimeConditionNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTimeConditionNode::CDefinition) | class | differs |

