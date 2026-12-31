> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerStaticAdditiveSynth::CGainScalePerInstance"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerStaticAdditiveSynth::CGainScalePerInstance

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flMinVolume` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Quietest Volume" |
| `m_nInstancesAtMinVolume` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "\# Instances Playing Until We Get Louder Than Quietest Volume" |
| `m_flMaxVolume` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Loudest Volume" |
| `m_nInstancesAtMaxVolume` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "\# Instances Playing Required To Reach Loudest Volume" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerStaticAdditiveSynth.CHarmonic](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CHarmonic) | `m_volumeScaling` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerStaticAdditiveSynth::CGainScalePerInstance](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerStaticAdditiveSynth::CGainScalePerInstance) | class | differs |

