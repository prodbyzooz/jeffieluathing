> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTransitionNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTransitionNode::CDefinition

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
| `m_nTargetStateNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nDurationOverrideNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_timeOffsetOverrideNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_startBoneMaskNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_boneMaskBlendInTimePercentage` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 28 (0x1C) | - | - | - |
| `m_flTimeOffset` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_transitionOptions` | [CNmBitFlags](/cs2/dumped_data/schema/animlib/CNmBitFlags) | 36 (0x24) | - | - | - |
| `m_targetSyncIDNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_blendWeightEasing` | [NmEasingOperation\_t](/cs2/dumped_data/schema/animlib/NmEasingOperation_t) | 42 (0x2A) | - | - | - |
| `m_rootMotionBlend` | [NmRootMotionBlendMode\_t](/cs2/dumped_data/schema/animlib/NmRootMotionBlendMode_t) | 43 (0x2B) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTransitionNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTransitionNode::CDefinition) | class | differs |

