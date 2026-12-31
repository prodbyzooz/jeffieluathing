> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerBase"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerBase

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`
- `MVDataNodeType`: 1
- `MPropertyPolymorphicClass`
- `MVDataFileExtension`: "vsnd"
- `MVDataSingleton`
- `MPropertyFriendlyName`: "VSND Container"
- `MPropertyDescription`: "Voice Container Base"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerVMixSnd](/cs2/dumped_data/schema/soundsystem/CVoiceContainerVMixSnd) | - | soundsystem | class |
| [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | `m_pSound` | soundsystem\_voicecontainers | - |
| [CSoundContainerReferenceArray](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReferenceArray) | `m_pSounds` | soundsystem\_voicecontainers | - |
| [CVoiceContainerBlender](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBlender) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerDefault](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerDefault) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerEnum](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerEnum) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerLoopTrigger](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopTrigger) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerLoopXFade](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopXFade) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerMultiBlender](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerMultiBlender) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerParameterBlender](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerParameterBlender) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerSelector](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSelector) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerSet](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSet) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerSwitch](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSwitch) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerVsndTrigger](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndTrigger) | - | soundsystem\_voicecontainers | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerBase](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) | class | differs |

