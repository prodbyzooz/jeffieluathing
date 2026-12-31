> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixFilterChannelSet_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixFilterChannelSet\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FILTER_ALL_CHANNELS` | `0` | `0x00` | `MPropertyFriendlyName`: "All Channels" |
| `FILTER_LEFT_ONLY` | `1` | `0x01` | `MPropertyFriendlyName`: "Left Only" |
| `FILTER_RIGHT_ONLY` | `2` | `0x02` | `MPropertyFriendlyName`: "Right Only" |
| `FILTER_MID_ONLY` | `3` | `0x03` | `MPropertyFriendlyName`: "Mid Only" |
| `FILTER_SIDE_ONLY` | `4` | `0x04` | `MPropertyFriendlyName`: "Side Only" |
| `FILTER_CHANNEL_SET_MAX` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixEQFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixEQFilterDesc_t) | `m_nChannelSet` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixFilterChannelSet\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixFilterChannelSet_t) | enum | identical |

