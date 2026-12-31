> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqPoseParamDesc"
navbar: dynamic
asidebar: hide
---
# CSeqPoseParamDesc

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_flStart` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flEnd` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flLoop` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_bLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSequenceGroupData](/cs2/dumped_data/schema/animationsystem/CSequenceGroupData) | `m_localPoseParamArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqPoseParamDesc](/deadlock/dumped_data/schema/animationsystem/CSeqPoseParamDesc) | class | differs |

