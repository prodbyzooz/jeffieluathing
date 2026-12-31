> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmStateNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmStateNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `176 (0xB0)`
- Size bytes: `176`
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
| `m_nChildNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_entryEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 24 (0x18) | - | - | - |
| `m_executeEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 56 (0x38) | - | - | - |
| `m_exitEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 88 (0x58) | - | - | - |
| `m_timedRemainingEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmStateNode.TimedEvent\_t](/cs2/dumped_data/schema/animlib/CNmStateNode::TimedEvent_t)&gt; | 120 (0x78) | - | - | - |
| `m_timedElapsedEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmStateNode.TimedEvent\_t](/cs2/dumped_data/schema/animlib/CNmStateNode::TimedEvent_t)&gt; | 144 (0x90) | - | - | - |
| `m_nLayerWeightNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_nLayerRootMotionWeightNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 170 (0xAA) | - | - | - |
| `m_nLayerBoneMaskNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_bIsOffState` | [boolean](/cs2/api_reference/lua/base#boolean) | 174 (0xAE) | - | - | - |
| `m_bUseActualElapsedTimeInStateForTimedEvents` | [boolean](/cs2/api_reference/lua/base#boolean) | 175 (0xAF) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmStateNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmStateNode::CDefinition) | class | differs |

