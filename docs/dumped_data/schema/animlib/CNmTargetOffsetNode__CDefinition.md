> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTargetOffsetNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTargetOffsetNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `CNmTargetValueNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmTargetValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTargetValueNode::CDefinition) (class)
- [CNmValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmValueNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInputValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_bIsBoneSpaceOffset` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_rotationOffset` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 32 (0x20) | - | - | - |
| `m_translationOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 48 (0x30) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmValueNode.CDefinition

No fields.

## Inherited Fields From CNmTargetValueNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTargetOffsetNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTargetOffsetNode::CDefinition) | class | differs |

