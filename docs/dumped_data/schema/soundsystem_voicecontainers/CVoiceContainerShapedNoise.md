> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerShapedNoise"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerShapedNoise

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `336 (0x0150)`
- Size bytes: `336`
- Parent: `CVoiceContainerGenerator`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Wind Generator Container"
- `MPropertyDescription`: "This is a synth meant to generate whoosh noises."

## Inheritance

- [CVoiceContainerGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) (class)
- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bUseCurveForFrequency` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | - |
| `m_flFrequency` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | `MPropertySuppressExpr`: "m\_bUseCurveForFrequency == 1" |
| `m_frequencySweep` | [value.View](/cs2/api_reference/engine/value#valueview) | 128 (0x80) | - | - | `MPropertySuppressExpr`: "m\_bUseCurveForFrequency == 0"<br />`MPropertyFriendlyName`: "Frequency Sweep" |
| `m_bUseCurveForResonance` | [boolean](/cs2/api_reference/lua/base#boolean) | 192 (0xC0) | - | - | - |
| `m_flResonance` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | `MPropertySuppressExpr`: "m\_bUseCurveForResonance == 1" |
| `m_resonanceSweep` | [value.View](/cs2/api_reference/engine/value#valueview) | 200 (0xC8) | - | - | `MPropertySuppressExpr`: "m\_bUseCurveForResonance == 0"<br />`MPropertyFriendlyName`: "Resonance Sweep" |
| `m_bUseCurveForAmplitude` | [boolean](/cs2/api_reference/lua/base#boolean) | 264 (0x0108) | - | - | - |
| `m_flGainInDecibels` | [number](/cs2/api_reference/lua/base#number) | 268 (0x010C) | - | - | `MPropertySuppressExpr`: "m\_bUseCurveForAmplitude == 1" |
| `m_gainSweep` | [value.View](/cs2/api_reference/engine/value#valueview) | 272 (0x0110) | - | - | `MPropertySuppressExpr`: "m\_bUseCurveForAmplitude == 0"<br />`MPropertyFriendlyName`: "Gain Sweep (in Decibels)" |

## Inherited Fields From CVoiceContainerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Inherited Fields From CVoiceContainerGenerator

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerShapedNoise](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerShapedNoise) | class | differs |

