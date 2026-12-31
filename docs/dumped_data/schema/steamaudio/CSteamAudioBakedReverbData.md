> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioBakedReverbData"
navbar: dynamic
asidebar: hide
---
# CSteamAudioBakedReverbData

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `552 (0x0228)`
- Size bytes: `552`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBands` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_scene` | [CSteamAudioSceneData](/cs2/dumped_data/schema/steamaudio/CSteamAudioSceneData) | 8 (0x08) | - | - | - |
| `m_probes` | [CSteamAudioProbeData](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeData) | 24 (0x18) | - | - | - |
| `m_grid` | [CSteamAudioProbeGrid](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeGrid) | 32 (0x20) | - | - | - |
| `m_reverbSettings` | [SteamAudioReverbSettings\_t](/cs2/dumped_data/schema/steamaudio/SteamAudioReverbSettings_t) | 120 (0x78) | - | - | - |
| `m_reverbClusteringSettings` | [SteamAudioReverbClusteringSettings\_t](/cs2/dumped_data/schema/steamaudio/SteamAudioReverbClusteringSettings_t) | 140 (0x8C) | - | - | - |
| `m_reverbCompressionSettings` | [SteamAudioReverbCompressionSettings\_t](/cs2/dumped_data/schema/steamaudio/SteamAudioReverbCompressionSettings_t) | 152 (0x98) | - | - | - |
| `m_clusteredProbes` | [CSteamAudioProbeData](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeData) | 160 (0xA0) | - | - | - |
| `m_vecClusterForProbe` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 168 (0xA8) | - | - | - |
| `m_compressedData` | [CSteamAudioCompressedReverb](/cs2/dumped_data/schema/steamaudio/CSteamAudioCompressedReverb) | 192 (0xC0) | - | - | - |
| `m_compressedClusteredData` | [CSteamAudioCompressedReverb](/cs2/dumped_data/schema/steamaudio/CSteamAudioCompressedReverb) | 288 (0x0120) | - | - | - |
| `m_movables` | [value.View](/cs2/api_reference/engine/value#valueview) | 384 (0x0180) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioBakedReverbData](/deadlock/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | class | differs |

