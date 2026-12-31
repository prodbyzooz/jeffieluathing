> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerTapePlayer"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerTapePlayer

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CVoiceContainerAsyncGenerator`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Tape Player"

## Inheritance

- [CVoiceContainerAsyncGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAsyncGenerator) (class)
- [CVoiceContainerGenerator](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerGenerator) (class)
- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bShouldWraparound` | [boolean](/cs2/api_reference/lua/base#boolean) | 136 (0x88) | - | - | - |
| `m_sourceAudio` | [value.View](/cs2/api_reference/engine/value#valueview) | 144 (0x90) | - | - | - |
| `m_flTapeSpeedAttackTime` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flTapeSpeedReleaseTime` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |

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

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerTapePlayer](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerTapePlayer) | class | differs |

