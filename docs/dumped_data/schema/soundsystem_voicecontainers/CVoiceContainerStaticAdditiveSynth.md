> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerStaticAdditiveSynth"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerStaticAdditiveSynth

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `CVoiceContainerAsyncGenerator`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Additive Synth Container"
- `MPropertyDescription`: "This is a static additive synth that can scale components of the synth based on how many instances are running."

## Inheritance

- [CVoiceContainerAsyncGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAsyncGenerator) (class)
- [CVoiceContainerGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) (class)
- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_tones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVoiceContainerStaticAdditiveSynth.CTone](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CTone)&gt; | 136 (0x88) | - | - | - |

## Inherited Fields From CVoiceContainerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Inherited Fields From CVoiceContainerGenerator

No fields.

## Inherited Fields From CVoiceContainerAsyncGenerator

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerStaticAdditiveSynth.CHarmonic](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CHarmonic) | `m_volumeScaling` | soundsystem\_voicecontainers | - |
| [CVoiceContainerStaticAdditiveSynth.CTone](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CTone) | `m_harmonics` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerStaticAdditiveSynth](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth) | class | differs |

