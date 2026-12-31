> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTimeControlledClipNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmTimeControlledClipNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `64 (0x40)`
- Size bytes: `64`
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
| `m_nPlayInReverseValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_bSampleRootMotion` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_nDataSlotIdx` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nTimeValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |
| `m_graphEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 24 (0x18) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTimeControlledClipNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmTimeControlledClipNode::CDefinition) | class | differs |

