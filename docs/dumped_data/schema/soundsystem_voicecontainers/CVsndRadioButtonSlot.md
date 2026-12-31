> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVsndRadioButtonSlot"
navbar: dynamic
asidebar: hide
---
# CVsndRadioButtonSlot

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `136 (0x88)`
- Size bytes: `136`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bEnableVsnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | `MPropertyGroupName`: "Vsnd"<br />`MPropertyFriendlyName`: "Enable Vsnd" |
| `m_vsnd` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 8 (0x08) | - | - | `MPropertyGroupName`: "Vsnd"<br />`MPropertyFriendlyName`: "Vsnd File" |
| `m_bEnableEndcap` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | `MPropertyGroupName`: "Endcap"<br />`MPropertyFriendlyName`: "Enable Endcap" |
| `m_endcapVsnd` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 48 (0x30) | - | - | `MPropertyGroupName`: "Endcap"<br />`MPropertyFriendlyName`: "Endcap Vsnd (Stop)" |
| `m_bEnableLoopcap` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | `MPropertyGroupName`: "Loopcap"<br />`MPropertyFriendlyName`: "Enable Loopcap" |
| `m_loopcapVsnd` | [CSoundContainerReference](/cs2/dumped_data/schema/soundsystem_voicecontainers/CSoundContainerReference) | 88 (0x58) | - | - | `MPropertyGroupName`: "Loopcap"<br />`MPropertyFriendlyName`: "Loopcap Vsnd (Loop)" |
| `m_group` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Group" |
| `m_volume` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | `MPropertyFriendlyName`: "Volume" |
| `m_fadeOut` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | `MPropertyFriendlyName`: "Fade Out (sec)" |
| `m_mode` | [EVsndPlaybackMode](/cs2/dumped_data/schema/soundsystem_voicecontainers/EVsndPlaybackMode) | 132 (0x84) | - | - | `MPropertyFriendlyName`: "Mode" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot1` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot2` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot3` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot4` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot5` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot6` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot7` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot8` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot9` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot10` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot11` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot12` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot13` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot14` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot15` | soundsystem\_voicecontainers | - |
| [CVoiceContainerVsndRadioButton](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | `m_slot16` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVsndRadioButtonSlot](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | class | differs |

