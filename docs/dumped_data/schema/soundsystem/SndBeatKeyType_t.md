> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatKeyType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SndBeatKeyType\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eSndBeatPatternTypeNone` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `eSndBeatPatternTypeKeys` | `1` | `0x01` | `MPropertyFriendlyName`: "Keys" |
| `eSndBeatPatternTypeKeyedFloats` | `2` | `0x02` | `MPropertyFriendlyName`: "Keyed Floats" |
| `eSndBeatPatternTypeKeyedSndEvts` | `3` | `0x03` | `MPropertyFriendlyName`: "Keyed Sound Events" |
| `eSndBeatPatternTypeKeyedMidi` | `4` | `0x04` | `MPropertyFriendlyName`: "Keyed Midi" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_playKeyType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatKeyType\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatKeyType_t) | enum | identical |

