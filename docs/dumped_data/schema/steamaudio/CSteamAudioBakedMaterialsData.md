> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioBakedMaterialsData"
navbar: dynamic
asidebar: hide
---
# CSteamAudioBakedMaterialsData

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_probes` | [CSteamAudioProbeData](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeData) | 0 (0x00) | - | - | - |
| `m_vecMaterialTokens` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 8 (0x08) | - | - | - |
| `m_vecMaterialWeights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioBakedMaterialsData](/deadlock/dumped_data/schema/steamaudio/CSteamAudioBakedMaterialsData) | class | differs |

