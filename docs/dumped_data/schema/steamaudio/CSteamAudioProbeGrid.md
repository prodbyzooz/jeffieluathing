> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSteamAudioProbeGrid"
navbar: dynamic
asidebar: hide
---
# CSteamAudioProbeGrid

Schema class in module `steamaudio`.

## Summary

- Kind: `class`
- Module: `steamaudio`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_aabb` | [AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t) | 0 (0x00) | - | - | - |
| `m_flSpacing` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nx` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_ny` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nz` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_vecLineSegments` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSteamAudioProbeLineSegment](/cs2/dumped_data/schema/steamaudio/CSteamAudioProbeLineSegment)&gt; | 40 (0x28) | - | - | - |
| `m_vecProbes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSteamAudioBakedReverbData](/cs2/dumped_data/schema/steamaudio/CSteamAudioBakedReverbData) | `m_grid` | steamaudio | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamaudio | [CSteamAudioProbeGrid](/deadlock/dumped_data/schema/steamaudio/CSteamAudioProbeGrid) | class | differs |

