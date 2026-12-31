> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmContactEvent"
navbar: dynamic
asidebar: hide
---
# CNmContactEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_configID` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_probeBoneID` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_vBoneLocalProbeDir` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_flProbeMaxDist` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_audioInfo` | [NmContactAudioInfo\_t](/cs2/dumped_data/schema/animlib/NmContactAudioInfo_t) | 56 (0x38) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmContactEvent](/deadlock/dumped_data/schema/animlib/CNmContactEvent) | class | differs |

