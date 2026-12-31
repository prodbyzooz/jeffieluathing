> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerSetElement"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerSetElement

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 0 (0x00) | - | - | - |
| `m_flVolumeDB` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Volume (in Decibels)" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerSet](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSet) | `m_soundsToPlay` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerSetElement](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSetElement) | class | differs |

