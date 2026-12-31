> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTargetSelectorNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTargetSelectorNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `CNmClipReferenceNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmClipReferenceNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmClipReferenceNode::CDefinition) (class)
- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_optionNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_flOrientationScoreWeight` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flPositionScoreWeight` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_parameterNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_bIgnoreInvalidOptions` | [boolean](/cs2/api_reference/lua/base#boolean) | 50 (0x32) | - | - | - |
| `m_bIsWorldSpaceTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 51 (0x33) | - | - | - |
| `m_alignmentBoneID` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Inherited Fields From CNmClipReferenceNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTargetSelectorNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTargetSelectorNode::CDefinition) | class | differs |

