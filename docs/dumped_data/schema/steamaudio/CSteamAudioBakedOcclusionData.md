> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioBakedOcclusionData"
navbar: dynamic
asidebar: hide
---
# CSteamAudioBakedOcclusionData

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_settings` | [SteamAudioCustomDataOcclusionSettings\_t](/cs2/dumped_data/schema/steamaudio/SteamAudioCustomDataOcclusionSettings_t) | 0 (0x00) | - | - | - |
| `m_probes` | [CSteamAudioProbeData](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeData) | 16 (0x10) | - | - | - |
| `m_vecPathingRatio` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_vecPathingDeviation` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_vecReflectionEnergy` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioBakedOcclusionData](/deadlock/dumped_data/schema/steamaudio/CSteamAudioBakedOcclusionData) | class | differs |

