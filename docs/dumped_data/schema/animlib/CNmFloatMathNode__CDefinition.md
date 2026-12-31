> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmFloatMathNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmFloatMathNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `CNmFloatValueNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmFloatValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFloatValueNode::CDefinition) (class)
- [CNmValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmValueNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInputValueNodeIdxA` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nInputValueNodeIdxB` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_bReturnAbsoluteResult` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |
| `m_bReturnNegatedResult` | [boolean](/cs2/api_reference/lua/base#boolean) | 21 (0x15) | - | - | - |
| `m_operator` | [CNmFloatMathNode.Operator\_t](/cs2/dumped_data/schema/animlib/CNmFloatMathNode::Operator_t) | 22 (0x16) | - | - | - |
| `m_flValueB` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmValueNode.CDefinition

No fields.

## Inherited Fields From CNmFloatValueNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmFloatMathNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmFloatMathNode::CDefinition) | class | differs |

