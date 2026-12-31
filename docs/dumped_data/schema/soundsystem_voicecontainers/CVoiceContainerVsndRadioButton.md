> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVoiceContainerVsndRadioButton"
navbar: dynamic
asidebar: hide
---
# CVoiceContainerVsndRadioButton

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `2304 (0x0900)`
- Size bytes: `2304`
- Parent: `CVoiceContainerBase`
- Inherited fields: `4`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Vsnd Radio Button"
- `MPropertyDescription`: "Plays vsnds based on membership in a numbered index."

## Inheritance

- [CVoiceContainerBase](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_namespace` | [string](/cs2/api_reference/lua/base#string) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Namespace" |
| `m_slot1` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 128 (0x80) | - | - | `MPropertyFriendlyName`: "Vsnd 01" |
| `m_slot2` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 264 (0x0108) | - | - | `MPropertyFriendlyName`: "Vsnd 02" |
| `m_slot3` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 400 (0x0190) | - | - | `MPropertyFriendlyName`: "Vsnd 03" |
| `m_slot4` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 536 (0x0218) | - | - | `MPropertyFriendlyName`: "Vsnd 04" |
| `m_slot5` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 672 (0x02A0) | - | - | `MPropertyFriendlyName`: "Vsnd 05" |
| `m_slot6` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 808 (0x0328) | - | - | `MPropertyFriendlyName`: "Vsnd 06" |
| `m_slot7` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 944 (0x03B0) | - | - | `MPropertyFriendlyName`: "Vsnd 07" |
| `m_slot8` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1080 (0x0438) | - | - | `MPropertyFriendlyName`: "Vsnd 08" |
| `m_slot9` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1216 (0x04C0) | - | - | `MPropertyFriendlyName`: "Vsnd 09" |
| `m_slot10` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1352 (0x0548) | - | - | `MPropertyFriendlyName`: "Vsnd 10" |
| `m_slot11` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1488 (0x05D0) | - | - | `MPropertyFriendlyName`: "Vsnd 11" |
| `m_slot12` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1624 (0x0658) | - | - | `MPropertyFriendlyName`: "Vsnd 12" |
| `m_slot13` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1760 (0x06E0) | - | - | `MPropertyFriendlyName`: "Vsnd 13" |
| `m_slot14` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 1896 (0x0768) | - | - | `MPropertyFriendlyName`: "Vsnd 14" |
| `m_slot15` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 2032 (0x07F0) | - | - | `MPropertyFriendlyName`: "Vsnd 15" |
| `m_slot16` | [CVsndRadioButtonSlot](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVsndRadioButtonSlot) | 2168 (0x0878) | - | - | `MPropertyFriendlyName`: "Vsnd 16" |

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
| Deadlock | soundsystem\_voicecontainers | [CVoiceContainerVsndRadioButton](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerVsndRadioButton) | class | differs |

