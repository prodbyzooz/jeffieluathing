> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerMultiBlender"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerMultiBlender

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Multi Blender"
- `MPropertyDescription`: "Blends any number of containers"

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_soundsToPlay` | [CSoundContainerReferenceArray](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReferenceArray) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Sounds To Blend" |
| `m_flBlendFactor` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | `MPropertyFriendlyName`: "Blend Amount (0.0 = 100% first sound, 1.0 = 100% last sound)" |
| `m_flCrossover` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | `MPropertyFriendlyName`: "Crossfade Amount (0.0 = no crossfade, 1.0 = constant crossfading)" |

## Inherited Fields From CVoiceContainerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerMultiBlender](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerMultiBlender) | class | differs |

