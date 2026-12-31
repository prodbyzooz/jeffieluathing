> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerAmpedDecayingSineWave"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerAmpedDecayingSineWave

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `136 (0x88)`
- Size bytes: `136`
- Parent: `CVoiceContainerDecayingSineWave`
- Inherited fields: `6`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "TESTBED: Amped Decaying Sine Wave Container"
- `MPropertyDescription`: "Bytecode instruction"

## Inheritance

- [CVoiceContainerDecayingSineWave](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerDecayingSineWave) (class)
- [CVoiceContainerGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) (class)
- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flGainAmount` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | `MPropertyFriendlyName`: "Attenuation Amount (dB)"<br />`MPropertyDescription`: "The amount of attenuation ." |

## Inherited Fields From CVoiceContainerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Inherited Fields From CVoiceContainerGenerator

No fields.

## Inherited Fields From CVoiceContainerDecayingSineWave

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flFrequency` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Frequency (Hz)"<br />`MPropertyDescription`: "The frequency of this sine tone." |
| `m_flDecayTime` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | `MPropertyFriendlyName`: "Decay Time (Seconds)"<br />`MPropertyDescription`: "The frequency of this sine tone." |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerAmpedDecayingSineWave](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAmpedDecayingSineWave) | class | differs |

