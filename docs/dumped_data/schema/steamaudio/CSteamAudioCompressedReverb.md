> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioCompressedReverb"
navbar: dynamic
asidebar: hide
---
# CSteamAudioCompressedReverb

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
| `m_nChannels` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nBands` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nBins` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nProbes` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_vecNumSingularValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_vecDictionary` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 40 (0x28) | - | - | - |
| `m_vecCompressedData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 64 (0x40) | - | - | - |
| `m_pCompressedData` | [value.View](/cs2/api_reference/engine/value#valueview) | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_compressedData` | steamaudio | - |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_compressedClusteredData` | steamaudio | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioCompressedReverb](/deadlock/dumped_data/schema/steamaudio/CSteamAudioCompressedReverb) | class | differs |

