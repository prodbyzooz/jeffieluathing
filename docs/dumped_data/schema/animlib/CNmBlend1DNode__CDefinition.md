> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmBlend1DNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmBlend1DNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CNmParameterizedBlendNode.CDefinition`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CNmParameterizedBlendNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmParameterizedBlendNode::CDefinition) (class)
- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_parameterization` | [CNmParameterizedBlendNode.Parameterization\_t](/cs2/dumped_data/schema/animlib/CNmParameterizedBlendNode::Parameterization_t) | 48 (0x30) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Inherited Fields From CNmParameterizedBlendNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sourceNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_nInputParameterValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_bAllowLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 42 (0x2A) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmBlend1DNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmBlend1DNode::CDefinition) | class | differs |

