> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerAsyncGenerator"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerAsyncGenerator

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `136 (0x88)`
- Size bytes: `136`
- Parent: `CVoiceContainerGenerator`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CVoiceContainerGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) (class)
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

## Inherited Fields From CVoiceContainerGenerator

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerGranulator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGranulator) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerRandomSampler](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerRandomSampler) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerStaticAdditiveSynth](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth) | - | soundsystem\_voicecontainers | class |
| [CVoiceContainerTapePlayer](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerTapePlayer) | - | soundsystem\_voicecontainers | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerAsyncGenerator](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAsyncGenerator) | class | identical |

