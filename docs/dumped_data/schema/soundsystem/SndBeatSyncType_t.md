> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatSyncType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SndBeatSyncType\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eSndBeatSyncTypeInvalid` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `eSndBeatSyncTypeReset` | `1` | `0x01` | `MPropertyFriendlyName`: "Reset" |
| `eSndBeatSyncTypeSeekImmediate` | `2` | `0x02` | `MPropertyFriendlyName`: "Seek Immediate" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_syncType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatSyncType\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatSyncType_t) | enum | identical |

