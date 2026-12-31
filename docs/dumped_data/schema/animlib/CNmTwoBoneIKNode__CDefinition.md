> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTwoBoneIKNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTwoBoneIKNode::CDefinition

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
| `m_effectorBoneID` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_nEffectorTargetNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nEnabledNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `m_flBlendTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_blendMode` | [NmIKBlendMode\_t](/cs2/dumped_data/schema/animlib/NmIKBlendMode_t) | 40 (0x28) | - | - | - |
| `m_bIsTargetInWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |
| `m_flChainRotationWeight` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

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
| Deadlock | animlib | [CNmTwoBoneIKNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTwoBoneIKNode::CDefinition) | class | differs |

