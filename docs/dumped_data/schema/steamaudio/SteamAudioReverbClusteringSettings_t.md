> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SteamAudioReverbClusteringSettings_t"
navbar: dynamic
asidebar: hide
---
# SteamAudioReverbClusteringSettings\_t

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bEnableClustering` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_nCubeMapResolution` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flDepthThreshold` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_reverbClusteringSettings` | steamaudio | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [SteamAudioReverbClusteringSettings\_t](/deadlock/dumped_data/schema/steamaudio/SteamAudioReverbClusteringSettings_t) | class | differs |

