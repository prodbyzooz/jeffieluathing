> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerParameterBlender"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerParameterBlender

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `456 (0x01C8)`
- Size bytes: `456`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Parameter Blender"
- `MPropertyDescription`: "Blends two containers according to parameter curves."

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_firstSound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "First Sound" |
| `m_secondSound` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 152 (0x98) | - | - | `MPropertyFriendlyName`: "Second Sound" |
| `m_bEnableOcclusionBlend` | [boolean](/cs2/api_reference/lua/base#boolean) | 184 (0xB8) | - | - | `MPropertyStartGroup`: "Occlusion"<br />`MPropertyFriendlyName`: "Enable Occlusion Blend" |
| `m_curve1` | [value.View](/cs2/api_reference/engine/value#valueview) | 192 (0xC0) | - | - | `MPropertySuppressExpr`: "m\_bEnableOcclusionBlend == false"<br />`MPropertyFriendlyName`: "First Curve" |
| `m_curve2` | [value.View](/cs2/api_reference/engine/value#valueview) | 256 (0x0100) | - | - | `MPropertySuppressExpr`: "m\_bEnableOcclusionBlend == false"<br />`MPropertyFriendlyName`: "Second Curve" |
| `m_bEnableDistanceBlend` | [boolean](/cs2/api_reference/lua/base#boolean) | 320 (0x0140) | - | - | `MPropertyStartGroup`: "Distance"<br />`MPropertyFriendlyName`: "Enable Distance Blend" |
| `m_curve3` | [value.View](/cs2/api_reference/engine/value#valueview) | 328 (0x0148) | - | - | `MPropertySuppressExpr`: "m\_bEnableDistanceBlend == false"<br />`MPropertyFriendlyName`: "First Curve" |
| `m_curve4` | [value.View](/cs2/api_reference/engine/value#valueview) | 392 (0x0188) | - | - | `MPropertySuppressExpr`: "m\_bEnableDistanceBlend == false"<br />`MPropertyFriendlyName`: "Second Curve" |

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
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerParameterBlender](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerParameterBlender) | class | differs |

