> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioBakedDimensionsData"
navbar: dynamic
asidebar: hide
---
# CSteamAudioBakedDimensionsData

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `296 (0x0128)`
- Size bytes: `296`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_settings` | [SteamAudioCustomDataDimensionsSettings\_t](/cs2/dumped_data/schema/steamaudio/SteamAudioCustomDataDimensionsSettings_t) | 0 (0x00) | - | - | - |
| `m_probes` | [CSteamAudioProbeData](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeData) | 24 (0x18) | - | - | - |
| `m_vecInOut` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |
| `m_vecSize` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 56 (0x38) | - | - | - |
| `m_vecOutsideField` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSteamAudioAmbisonicsField](/cs2/dumped_data/schema/steamaudio/CSteamAudioAmbisonicsField)&gt; | 80 (0x50) | - | - | - |
| `m_vecInsideSmallSizeField` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSteamAudioAmbisonicsField](/cs2/dumped_data/schema/steamaudio/CSteamAudioAmbisonicsField)&gt; | 104 (0x68) | - | - | - |
| `m_movables` | [value.View](/cs2/api_reference/engine/value#valueview) | 128 (0x80) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioBakedDimensionsData](/deadlock/dumped_data/schema/steamaudio/CSteamAudioBakedDimensionsData) | class | differs |

