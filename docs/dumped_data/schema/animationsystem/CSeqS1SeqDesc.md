> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqS1SeqDesc"
navbar: dynamic
asidebar: hide
---
# CSeqS1SeqDesc

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `288 (0x0120)`
- Size bytes: `288`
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
| `m_fetch` | [CSeqMultiFetch](/cs2/dumped_data/schema/animationsystem/CSeqMultiFetch) | 32 (0x20) | - | - | - |
| `m_nLocalWeightlist` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_autoLayerArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqAutoLayer](/cs2/dumped_data/schema/animationsystem/CSeqAutoLayer)&gt; | 152 (0x98) | - | - | - |
| `m_IKLockArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSeqIKLock](/cs2/dumped_data/schema/animationsystem/CSeqIKLock)&gt; | 176 (0xB0) | - | - | - |
| `m_transition` | [CSeqTransition](/cs2/dumped_data/schema/animationsystem/CSeqTransition) | 200 (0xC8) | - | - | - |
| `m_SequenceKeys` | [value.View](/cs2/api_reference/engine/value#valueview) | 208 (0xD0) | - | - | - |
| `m_LegacyKeyValueText` | [string](/cs2/api_reference/lua/base#string) | 224 (0xE0) | - | - | `MKV3TransferName`: "m\_keyValueText" |
| `m_activityArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimActivity](/cs2/dumped_data/schema/animationsystem/CAnimActivity)&gt; | 240 (0xF0) | - | - | - |
| `m_footMotion` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFootMotion](/cs2/dumped_data/schema/modellib/CFootMotion)&gt; | 264 (0x0108) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSequenceGroupData](/cs2/dumped_data/schema/animationsystem/CSequenceGroupData) | `m_localS1SeqDescArray` | animationsystem | - |
| [CSequenceGroupData](/cs2/dumped_data/schema/animationsystem/CSequenceGroupData) | `m_localMultiSeqDescArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqS1SeqDesc](/deadlock/dumped_data/schema/animationsystem/CSeqS1SeqDesc) | class | differs |

