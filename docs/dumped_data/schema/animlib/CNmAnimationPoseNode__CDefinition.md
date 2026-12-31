> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmAnimationPoseNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmAnimationPoseNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `40 (0x28)`
- Size bytes: `40`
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
| `m_nPoseTimeValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nDataSlotIdx` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_inputTimeRemapRange` | [value.View](/cs2/api_reference/engine/value#valueview) | 20 (0x14) | - | - | - |
| `m_flUserSpecifiedTime` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_bUseFramesAsInput` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmAnimationPoseNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmAnimationPoseNode::CDefinition) | class | differs |

