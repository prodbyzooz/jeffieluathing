> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTargetWarpNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTargetWarpNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `56 (0x38)`
- Size bytes: `56`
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
| `m_samplingMode` | [CNmRootMotionData.SamplingMode\_t](/cs2/dumped_data/schema/animlib/CNmRootMotionData::SamplingMode_t) | 20 (0x14) | - | - | - |
| `m_targetUpdateRule` | [CNmTargetWarpNode.TargetUpdateRule\_t](/cs2/dumped_data/schema/animlib/CNmTargetWarpNode::TargetUpdateRule_t) | 21 (0x15) | - | - | - |
| `m_bAlignWithTargetAtLastWarpEvent` | [boolean](/cs2/api_reference/lua/base#boolean) | 22 (0x16) | - | - | - |
| `m_flSamplingPositionErrorThresholdSq` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flMaxTangentLength` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flLerpFallbackDistanceThreshold` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flTargetUpdateDistanceThreshold` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flTargetUpdateAngleThresholdRadians` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_alignmentBoneID` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTargetWarpNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTargetWarpNode::CDefinition) | class | differs |

