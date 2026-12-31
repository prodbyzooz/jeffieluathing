> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSoundContainerReferenceArray"
navbar: dynamic
asidebar: hide
---
# CSoundContainerReferenceArray

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Sound Array"
- `MPropertyDescription`: "Reference to list of vsnd files or other containers."

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bUseReference` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Use Vsnd File" |
| `m_sounds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 8 (0x08) | - | - | `MPropertySuppressExpr`: "m\_bUseReference == 0"<br />`MPropertyFriendlyName`: "Vsnd File" |
| `m_pSounds` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase)&gt; | 32 (0x20) | - | - | `MPropertySuppressExpr`: "m\_bUseReference == 1"<br />`MPropertyFriendlyName`: "Vsnd Container" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerEnum](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerEnum) | `m_soundsToPlay` | soundsystem\_voicecontainers | - |
| [CVoiceContainerMultiBlender](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerMultiBlender) | `m_soundsToPlay` | soundsystem\_voicecontainers | - |
| [CVoiceContainerSelector](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSelector) | `m_soundsToPlay` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CSoundContainerReferenceArray](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReferenceArray) | class | differs |

