> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SteamAudioReverbCompressionSettings_t"
navbar: dynamic
asidebar: hide
---
# SteamAudioReverbCompressionSettings\_t

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bEnableCompression` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_flQuality` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_reverbCompressionSettings` | steamaudio | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [SteamAudioReverbCompressionSettings\_t](/deadlock/dumped_data/schema/steamaudio/SteamAudioReverbCompressionSettings_t) | class | differs |

