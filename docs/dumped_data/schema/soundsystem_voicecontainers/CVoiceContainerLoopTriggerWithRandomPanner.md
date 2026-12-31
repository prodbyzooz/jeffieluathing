> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerLoopTriggerWithRandomPanner"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerLoopTriggerWithRandomPanner

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `200 (0xC8)`
- Size bytes: `200`
- Parent: `CVoiceContainerLoopTrigger`
- Inherited fields: `9`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "LoopTriggerWithRandomPanner"
- `MPropertyDescription`: "Continuously retriggers a sound and optionally fades to the new instance. Sends a new Random panning value to a control input on each retrigger"

## Inheritance

- [CVoiceContainerLoopTrigger](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopTrigger) (class)
- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_randomPannerControls` | [CRandomPannerControls](/cs2/dumped_data/schema/soundsystem_voicecontainers/CRandomPannerControls) | 168 (0xA8) | - | - | `MPropertyFriendlyName`: "Random Panner Control" |

## Inherited Fields From CVoiceContainerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRegisteredVMix` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_nResourceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 20 (0x14) | - | - | - |
| `m_vSound` | [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_pEnvelopeAnalyzer` | [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase)? | 112 (0x70) | - | - | `MPropertySuppressExpr`: true |

## Inherited Fields From CVoiceContainerLoopTrigger

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flRetriggerTimeMin` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_flRetriggerTimeMax` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flFadeTime` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_bCrossFade` | [boolean](/cs2/api_reference/lua/base#boolean) | 132 (0x84) | - | - | - |
| `m_sound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 136 (0x88) | - | - | `MPropertyFriendlyName`: "Vsnd Reference" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerLoopTriggerWithRandomPanner](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopTriggerWithRandomPanner) | class | differs |

