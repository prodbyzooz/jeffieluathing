> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmRootMotionOverrideNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmRootMotionOverrideNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `CNmPassthroughNode.CDefinition`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CNmPassthroughNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPassthroughNode::CDefinition) (class)
- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_desiredMovingVelocityNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_desiredFacingDirectionNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 26 (0x1A) | - | - | - |
| `m_linearVelocityLimitNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_angularVelocityLimitNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 30 (0x1E) | - | - | - |
| `m_enabledNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_maxLinearVelocity` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_maxAngularVelocityRadians` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_overrideFlags` | [CNmBitFlags](/cs2/dumped_data/schema/animlib/CNmBitFlags) | 44 (0x2C) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Inherited Fields From CNmPassthroughNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nChildNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmRootMotionOverrideNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmRootMotionOverrideNode::CDefinition) | class | differs |

