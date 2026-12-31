> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerEnvelopeAnalyzer"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerEnvelopeAnalyzer

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `CVoiceContainerAnalysisBase`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Envelope Analyzer"
- `MPropertyDescription`: "Generates an Envelope Curve on compile"

## Inheritance

- [CVoiceContainerAnalysisBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_mode` | [EMode\_t](/cs2/dumped_data/schema/soundsystem_voicecontainers/EMode_t) | 72 (0x48) | - | - | `MPropertyFriendlyName`: "Envelope Mode" |
| `m_fAnalysisWindowMs` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | `MPropertyFriendlyName`: "Analysis Window" |
| `m_flThreshold` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | `MPropertyFriendlyName`: "Threshold" |

## Inherited Fields From CVoiceContainerAnalysisBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_curve` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Envelope Curve" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerEnvelopeAnalyzer](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerEnvelopeAnalyzer) | class | differs |

