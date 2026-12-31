> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerGenerator"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerGenerator

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CVoiceContainerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerAsyncGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAsyncGenerator) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerDecayingSineWave](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerDecayingSineWave) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerNull](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerNull) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerRealtimeFMSineWave](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerRealtimeFMSineWave) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerShapedNoise](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerShapedNoise) | - | soundsystem\_voicecontainers | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerGenerator](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) | class | identical |

