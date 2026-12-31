> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSndBeatTrack"
navbar: dynamic
asidebar: hide
---
# CSndBeatTrack

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyArrayElementNameKey`: "m\_name"
- `MVDataAnonymousNode`
- `MVDataOutlinerNameExpr`: "m\_name"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Track Name" |
| `m_playbackType` | [SndBeatTrackPlaybackType\_t](/cs2/dumped_data/schema/soundsystem/SndBeatTrackPlaybackType_t) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Playback Mode" |
| `m_nTranspose` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | `MPropertyFriendlyName`: "Transpose" |
| `m_bSyncToVoice` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Sync To Voice" |
| `m_flBPM` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | `MPropertyFriendlyName`: "BPM" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPatternManager](/cs2/dumped_data/schema/soundsystem/CSndBeatPatternManager) | `m_vecActiveTracks` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSndBeatTrack](/deadlock/dumped_data/schema/soundsystem/CSndBeatTrack) | class | differs |

