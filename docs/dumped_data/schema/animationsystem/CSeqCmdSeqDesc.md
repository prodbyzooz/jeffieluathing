> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqCmdSeqDesc"
navbar: dynamic
asidebar: hide
---
# CSeqCmdSeqDesc

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_flags` | [CSeqSeqDescFlag](/cs2/dumped_data/schema/animationsystem/CSeqSeqDescFlag) | 16 (0x10) | - | - | - |
| `m_transition` | [CSeqTransition](/cs2/dumped_data/schema/animationsystem/CSeqTransition) | 28 (0x1C) | - | - | - |
| `m_nFrameRangeSequence` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nFrameCount` | [number](/cs2/api_reference/lua/base#number) | 38 (0x26) | - | - | - |
| `m_flFPS` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nSubCycles` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_numLocalResults` | [number](/cs2/api_reference/lua/base#number) | 46 (0x2E) | - | - | - |
| `m_cmdLayerArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqCmdLayer](/cs2/dumped_data/schema/animationsystem/CSeqCmdLayer)&gt; | 48 (0x30) | - | - | - |
| `m_eventArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimEventDefinition](/cs2/dumped_data/schema/animationsystem/CAnimEventDefinition)&gt; | 72 (0x48) | - | - | - |
| `m_activityArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimActivity](/cs2/dumped_data/schema/animationsystem/CAnimActivity)&gt; | 96 (0x60) | - | - | - |
| `m_poseSettingArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqPoseSetting](/cs2/dumped_data/schema/animationsystem/CSeqPoseSetting)&gt; | 120 (0x78) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSequenceGroupData](/cs2/dumped_data/schema/animationsystem/CSequenceGroupData) | `m_localCmdSeqDescArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqCmdSeqDesc](/deadlock/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | class | differs |

