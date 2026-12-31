> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSequenceGroupData"
navbar: dynamic
asidebar: hide
---
# CSequenceGroupData

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `312 (0x0138)`
- Size bytes: `312`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_localSequenceNameArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 40 (0x28) | - | - | - |
| `m_localS1SeqDescArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc)&gt; | 64 (0x40) | - | - | - |
| `m_localMultiSeqDescArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc)&gt; | 88 (0x58) | - | - | - |
| `m_localSynthAnimDescArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqSynthAnimDesc](/cs2/dumped_data/schema/animationsystem/CSeqSynthAnimDesc)&gt; | 112 (0x70) | - | - | - |
| `m_localCmdSeqDescArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc)&gt; | 136 (0x88) | - | - | - |
| `m_localBoneMaskArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqBoneMaskList](/cs2/dumped_data/schema/animationsystem/CSeqBoneMaskList)&gt; | 160 (0xA0) | - | - | - |
| `m_localScaleSetArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqScaleSet](/cs2/dumped_data/schema/animationsystem/CSeqScaleSet)&gt; | 184 (0xB8) | - | - | - |
| `m_localBoneNameArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 208 (0xD0) | - | - | - |
| `m_localNodeName` | [string](/cs2/api_reference/lua/base#string) | 232 (0xE8) | - | - | - |
| `m_localPoseParamArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqPoseParamDesc](/cs2/dumped_data/schema/animationsystem/CSeqPoseParamDesc)&gt; | 248 (0xF8) | - | - | - |
| `m_keyValues` | [value.View](/cs2/api_reference/engine/value#valueview) | 272 (0x0110) | - | - | - |
| `m_localIKAutoplayLockArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqIKLock](/cs2/dumped_data/schema/animationsystem/CSeqIKLock)&gt; | 288 (0x0120) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSequenceGroupData](/deadlock/dumped_data/schema/animationsystem/CSequenceGroupData) | class | differs |

