> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatSyncStartType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SndBeatSyncStartType\_t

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
| `eSndBeatSyncStartTypeInvalid` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `eSndBeatSyncStartTypeImmediate` | `1` | `0x01` | `MPropertyFriendlyName`: "Immediate" |
| `eSndBeatSyncStartTypeQueue` | `2` | `0x02` | `MPropertyFriendlyName`: "Queue" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_syncStartType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatSyncStartType\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatSyncStartType_t) | enum | identical |

