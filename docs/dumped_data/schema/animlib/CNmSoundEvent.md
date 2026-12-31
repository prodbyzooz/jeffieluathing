> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmSoundEvent"
navbar: dynamic
asidebar: hide
---
# CNmSoundEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_relevance` | [CNmEventRelevance\_t](/cs2/dumped_data/schema/animlib/CNmEventRelevance_t) | 24 (0x18) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_position` | [CNmSoundEvent.Position\_t](/cs2/dumped_data/schema/animlib/CNmSoundEvent::Position_t) | 40 (0x28) | - | - | - |
| `m_attachmentName` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `m_tags` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `m_bContinuePlayingSoundAtDurationEnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_flDurationInterruptionThreshold` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmSoundEvent](/deadlock/dumped_data/schema/animlib/CNmSoundEvent) | class | differs |

