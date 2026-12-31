> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerLoopXFade"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerLoopXFade

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Loop XFade"
- `MPropertyDescription`: "Sample accurate looping with xfade capabilities."

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Vsnd Reference" |
| `m_flLoopEnd` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flLoopStart` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flFadeOut` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_flFadeIn` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_bPlayHead` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | - |
| `m_bPlayTail` | [boolean](/cs2/api_reference/lua/base#boolean) | 169 (0xA9) | - | - | - |
| `m_bEqualPow` | [boolean](/cs2/api_reference/lua/base#boolean) | 170 (0xAA) | - | - | - |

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
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerLoopXFade](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopXFade) | class | differs |

