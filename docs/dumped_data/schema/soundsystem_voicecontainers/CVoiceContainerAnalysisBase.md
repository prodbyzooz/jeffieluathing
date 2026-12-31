> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerAnalysisBase"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerAnalysisBase

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataNodeType`: 1
- `MPropertyPolymorphicClass`
- `MPropertyFriendlyName`: "Analysis Container"
- `MPropertyDescription`: "Does Not Play Sound, member of CVoiceContainerDefaultDefault"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_curve` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Envelope Curve" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) | `m_pEnvelopeAnalyzer` | soundsystem\_voicecontainers | - |
| [CVoiceContainerEnvelopeAnalyzer](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerEnvelopeAnalyzer) | - | soundsystem\_voicecontainers | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerAnalysisBase](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerAnalysisBase) | class | differs |

