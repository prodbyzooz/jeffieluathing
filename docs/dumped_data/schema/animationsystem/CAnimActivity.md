> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimActivity"
navbar: dynamic
asidebar: hide
---
# CAnimActivity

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
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nActivity` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nWeight` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDesc](/cs2/dumped_data/schema/animationsystem/CAnimDesc) | `m_activityArray` | animationsystem | - |
| [CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | `m_activityArray` | animationsystem | - |
| [CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc) | `m_activityArray` | animationsystem | - |
| [CSeqSynthAnimDesc](/cs2/dumped_data/schema/animationsystem/CSeqSynthAnimDesc) | `m_activityArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimActivity](/deadlock/dumped_data/schema/animationsystem/CAnimActivity) | class | differs |

