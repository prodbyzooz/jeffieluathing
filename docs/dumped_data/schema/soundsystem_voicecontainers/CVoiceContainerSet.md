> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerSet"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerSet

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

- `MPropertyFriendlyName`: "Container Set"
- `MPropertyDescription`: "An array of containers that are played all at once."

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_soundsToPlay` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVoiceContainerSetElement](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSetElement)&gt; | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Container List" |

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
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerSet](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSet) | class | differs |

