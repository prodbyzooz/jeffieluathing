> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerLoopTrigger"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerLoopTrigger

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `168 (0xA8)`
- Size bytes: `168`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "LoopTrigger"
- `MPropertyDescription`: "Continuously retriggers a sound and optionally fades to the new instance."

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flRetriggerTimeMin` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_flRetriggerTimeMax` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flFadeTime` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_bCrossFade` | [boolean](/cs2/api_reference/lua/base#boolean) | 132 (0x84) | - | - | - |
| `m_sound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 136 (0x88) | - | - | `MPropertyFriendlyName`: "Vsnd Reference" |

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
| [CVoiceContainerLoopTriggerWithRandomPanner](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopTriggerWithRandomPanner) | - | soundsystem\_voicecontainers | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerLoopTrigger](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopTrigger) | class | differs |

