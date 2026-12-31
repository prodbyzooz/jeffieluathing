> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerStaticAdditiveSynth::CHarmonic"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerStaticAdditiveSynth::CHarmonic

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nWaveform` | [EWaveform](/cs2/dumped_data/schema/soundsystem_voicecontainers/EWaveform) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Waveform" |
| `m_nFundamental` | [EMidiNote](/cs2/dumped_data/schema/soundsystem_voicecontainers/EMidiNote) | 1 (0x01) | - | - | `MPropertyFriendlyName`: "Note" |
| `m_nOctave` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Octave" |
| `m_flCents` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Cents To Detune ( -100:100 )" |
| `m_flPhase` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Phase ( 0 - 1 )" |
| `m_curve` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Envelope (Relative to Tone Envelope)" |
| `m_volumeScaling` | [CVoiceContainerStaticAdditiveSynth.CGainScalePerInstance](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CGainScalePerInstance) | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerStaticAdditiveSynth.CTone](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CTone) | `m_harmonics` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerStaticAdditiveSynth::CHarmonic](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CHarmonic) | class | differs |

