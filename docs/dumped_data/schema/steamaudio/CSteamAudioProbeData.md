> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioProbeData"
navbar: dynamic
asidebar: hide
---
# CSteamAudioProbeData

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
| `m_pProbeBatch` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSteamAudioBakedDimensionsData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedDimensionsData) | `m_probes` | steamaudio | - |
| [CSteamAudioBakedMaterialsData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedMaterialsData) | `m_probes` | steamaudio | - |
| [CSteamAudioBakedOcclusionData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedOcclusionData) | `m_probes` | steamaudio | - |
| [CSteamAudioBakedPathingData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedPathingData) | `m_probes` | steamaudio | - |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_probes` | steamaudio | - |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_clusteredProbes` | steamaudio | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioProbeData](/deadlock/dumped_data/schema/steamaudio/CSteamAudioProbeData) | class | differs |

