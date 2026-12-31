> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixSendOperator_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixSendOperator\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `2 (0x02)`
- Size bytes: `2`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ALL_VOICES` | `0` | `0x00` | `MPropertyFriendlyName`: "All" |
| `ROOM_VOICES` | `1` | `0x01` | `MPropertyFriendlyName`: "Room Voices" |
| `FACING_VOICES` | `2` | `0x02` | `MPropertyFriendlyName`: "Facing Voices" |
| `MIXGROUP_VOICES` | `3` | `0x03` | `MPropertyFriendlyName`: "By Mixgroup" |
| `NAMED_SEND` | `4` | `0x04` | `MPropertyFriendlyName`: "By Named Send" |
| `INVERSE_NAMED_SENDS` | `5` | `0x05` | `MPropertyFriendlyName`: "1 - (Sum of Named Sends)" |
| `INVERSE_TOTAL_SEND` | `6` | `0x06` | `MPropertyFriendlyName`: "1 - (Sum of all sends)" |
| `ALL_MAX_SEND` | `7` | `0x07` | `MPropertyFriendlyName`: "All Voices with max Send Value" |
| `TRACK` | `8` | `0x08` | `MPropertyFriendlyName`: "Send To Track" |
| `NO_VOICES` | `-1` | `0xFFFF` | `MPropertySuppressEnumerator` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixSubmix](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubmix) | `m_nSendOperator` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixSendOperator\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixSendOperator_t) | enum | identical |

