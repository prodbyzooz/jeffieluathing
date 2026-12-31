> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRandomPannerControls"
navbar: dynamic
asidebar: hide
---
# CRandomPannerControls

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Random Panner Control"
- `MPropertyDescription`: "Sets a control input every time it's instantiated"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_panningControlInputName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Panning Control Input Name" |
| `m_volumeControlInputName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Volume Control Input Name" |
| `m_flMinVolume` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Minimum Random Volume DB" |
| `m_flMaxVolume` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Maximum Random Volume DB" |
| `m_strVectorStackParam` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Forward Vector Stack Parameter Name" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerLoopTriggerWithRandomPanner](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerLoopTriggerWithRandomPanner) | `m_randomPannerControls` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CRandomPannerControls](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CRandomPannerControls) | class | differs |

