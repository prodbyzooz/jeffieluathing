> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatEventKeys_t"
navbar: dynamic
asidebar: hide
---
# SndBeatEventKeys\_t

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataBase`
- `MVDataNodeType`: 1

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flKey` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Key" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_vecPatternKeys` | soundsystem | - |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_vecSyncPatternKeys` | soundsystem | - |
| [SndBeatEventKeyedFloats\_t](/cs2/dumped_data/schema/soundsystem/SndBeatEventKeyedFloats_t) | - | soundsystem | class |
| [SndBeatEventKeyedMidiNotes\_t](/cs2/dumped_data/schema/soundsystem/SndBeatEventKeyedMidiNotes_t) | - | soundsystem | class |
| [SndBeatEventKeyedSndEvts\_t](/cs2/dumped_data/schema/soundsystem/SndBeatEventKeyedSndEvts_t) | - | soundsystem | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatEventKeys\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatEventKeys_t) | class | differs |

