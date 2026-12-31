> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmFloatCurveEventNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmFloatCurveEventNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `40 (0x28)`
- Size bytes: `40`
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
| `m_eventID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nDefaultNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flDefaultValue` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_eventConditionRules` | [CNmBitFlags](/cs2/dumped_data/schema/animlib/CNmBitFlags) | 32 (0x20) | - | - | - |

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
| Deadlock | animlib | [CNmFloatCurveEventNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmFloatCurveEventNode::CDefinition) | class | differs |

