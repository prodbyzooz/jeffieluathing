> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVSound"
navbar: dynamic
asidebar: hide
---
# CVSound

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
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
| `m_Sentences` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAudioSentence](/cs2/dumped_data/schema/soundsystem_voicecontainers/CAudioSentence)&gt; | 0 (0x00) | - | - | - |
| `m_nRate` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nFormat` | [CVSoundFormat\_t](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSoundFormat_t) | 20 (0x14) | - | - | - |
| `m_nChannels` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nLoopStart` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nSampleCount` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nStreamingSize` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nLoopEnd` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) | `m_vSound` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVSound](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVSound) | class | differs |

