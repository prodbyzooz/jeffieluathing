> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmOrientationWarpNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmOrientationWarpNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `32 (0x20)`
- Size bytes: `32`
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
| `m_nClipReferenceNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nTargetValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_bIsOffsetNode` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |
| `m_bIsOffsetRelativeToCharacter` | [boolean](/cs2/api_reference/lua/base#boolean) | 21 (0x15) | - | - | - |
| `m_bWarpTranslation` | [boolean](/cs2/api_reference/lua/base#boolean) | 22 (0x16) | - | - | - |
| `m_alignmentMode` | [CNmOrientationWarpNode.AlignmentMode\_t](/cs2/dumped_data/schema/animlib/CNmOrientationWarpNode::AlignmentMode_t) | 23 (0x17) | - | - | - |
| `m_samplingMode` | [CNmRootMotionData.SamplingMode\_t](/cs2/dumped_data/schema/animlib/CNmRootMotionData::SamplingMode_t) | 24 (0x18) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmOrientationWarpNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmOrientationWarpNode::CDefinition) | class | differs |

