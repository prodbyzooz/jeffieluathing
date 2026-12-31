> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SteamAudioCustomDataDimensionsSettings_t"
navbar: dynamic
asidebar: hide
---
# SteamAudioCustomDataDimensionsSettings\_t

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nAmbisonicsOrderOutsideField` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nAmbisonicsOrderInsideSizeField` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flOutsideThreshold` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flSizeThreshold` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flInsideThreshold` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSteamAudioBakedDimensionsData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedDimensionsData) | `m_settings` | steamaudio | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [SteamAudioCustomDataDimensionsSettings\_t](/deadlock/dumped_data/schema/steamaudio/SteamAudioCustomDataDimensionsSettings_t) | class | differs |

