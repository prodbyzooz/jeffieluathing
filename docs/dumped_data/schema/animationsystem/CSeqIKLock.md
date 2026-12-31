> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqIKLock"
navbar: dynamic
asidebar: hide
---
# CSeqIKLock

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flPosWeight` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flAngleWeight` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nLocalBone` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bBonesOrientedAlongPositiveX` | [boolean](/cs2/api_reference/lua/base#boolean) | 10 (0x0A) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc) | `m_IKLockArray` | animationsystem | - |
| [CSequenceGroupData](/cs2/dumped_data/schema/animationsystem/CSequenceGroupData) | `m_localIKAutoplayLockArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqIKLock](/deadlock/dumped_data/schema/animationsystem/CSeqIKLock) | class | differs |

