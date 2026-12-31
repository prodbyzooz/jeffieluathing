> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerBlender"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerBlender

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `192 (0xC0)`
- Size bytes: `192`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Blender"
- `MPropertyDescription`: "Blends two containers."

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_firstSound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 120 (0x78) | - | - | - |
| `m_secondSound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 152 (0x98) | - | - | - |
| `m_flBlendFactor` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |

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
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerBlender](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBlender) | class | differs |

