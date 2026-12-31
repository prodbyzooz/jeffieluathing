> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmParameterizedBlendNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmParameterizedBlendNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `CNmPoseNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sourceNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_nInputParameterValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_bAllowLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 42 (0x2A) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmBlend1DNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmBlend1DNode::CDefinition) | - | animlib | class |
| [CNmVelocityBlendNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmVelocityBlendNode::CDefinition) | - | animlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmParameterizedBlendNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmParameterizedBlendNode::CDefinition) | class | differs |

