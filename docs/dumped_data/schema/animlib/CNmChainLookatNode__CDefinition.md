> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmChainLookatNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmChainLookatNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `120 (0x78)`
- Size bytes: `120`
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
| `m_endEffectorBoneID` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_endEffectorForwardAxis` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_endEffectorOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |
| `m_nLookatTargetNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nEnabledNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 58 (0x3A) | - | - | - |
| `m_flBlendTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_chainWeights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 64 (0x40) | - | - | - |
| `m_nChainLength` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_bIsTargetInWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 113 (0x71) | - | - | - |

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
| Deadlock | animlib | [CNmChainLookatNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmChainLookatNode::CDefinition) | class | differs |

