> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmIDSwitchNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmIDSwitchNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `CNmIDValueNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmIDValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmIDValueNode::CDefinition) (class)
- [CNmValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmValueNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nSwitchValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nTrueValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_nFalseValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_falseValue` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_trueValue` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmValueNode.CDefinition

No fields.

## Inherited Fields From CNmIDValueNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmIDSwitchNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmIDSwitchNode::CDefinition) | class | differs |

