> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatEventType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SndBeatEventType\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eSndBeatEventTypeInvalid` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `eSndBeatEventTypeBeat` | `1` | `0x01` | `MPropertyFriendlyName`: "Beat" |
| `eSndBeatEventTypeBar` | `2` | `0x02` | `MPropertyFriendlyName`: "Bar" |
| `eSndBeatEventTypePhrase` | `3` | `0x03` | `MPropertyFriendlyName`: "Phrase" |
| `eSndBeatEventTypeLength` | `4` | `0x04` | `MPropertyFriendlyName`: "Length" |
| `eSndBeatEventTypeKeys` | `5` | `0x05` | `MPropertyFriendlyName`: "Keys" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_playEventType` | soundsystem | - |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_syncEventType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatEventType\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatEventType_t) | enum | identical |

