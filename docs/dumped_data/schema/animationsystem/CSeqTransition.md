> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqTransition"
navbar: dynamic
asidebar: hide
---
# CSeqTransition

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flFadeOutTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | `m_transition` | animationsystem | - |
| [CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc) | `m_transition` | animationsystem | - |
| [CSeqSynthAnimDesc](/cs2/dumped_data/schema/animationsystem/CSeqSynthAnimDesc) | `m_transition` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqTransition](/deadlock/dumped_data/schema/animationsystem/CSeqTransition) | class | differs |

