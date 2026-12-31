> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerStaticAdditiveSynth::CTone"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerStaticAdditiveSynth::CTone

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_harmonics` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVoiceContainerStaticAdditiveSynth.CHarmonic](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CHarmonic)&gt; | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Harmonics" |
| `m_curve` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Envelope" |
| `m_bSyncInstances` | [boolean](/cs2/api_reference/lua/base#boolean) | 88 (0x58) | - | - | `MPropertyFriendlyName`: "Play All Instances In Sync" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerStaticAdditiveSynth](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth) | `m_tones` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerStaticAdditiveSynth::CTone](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CTone) | class | differs |

