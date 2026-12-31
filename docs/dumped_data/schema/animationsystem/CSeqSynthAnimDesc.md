> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqSynthAnimDesc"
navbar: dynamic
asidebar: hide
---
# CSeqSynthAnimDesc

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `64 (0x40)`
- Size bytes: `64`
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
| `m_nLocalBaseReference` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nLocalBoneMask` | [number](/cs2/api_reference/lua/base#number) | 38 (0x26) | - | - | - |
| `m_activityArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimActivity](/cs2/dumped_data/schema/animationsystem/CAnimActivity)&gt; | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSequenceGroupData](/cs2/dumped_data/schema/animationsystem/CSequenceGroupData) | `m_localSynthAnimDescArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqSynthAnimDesc](/deadlock/dumped_data/schema/animationsystem/CSeqSynthAnimDesc) | class | differs |

