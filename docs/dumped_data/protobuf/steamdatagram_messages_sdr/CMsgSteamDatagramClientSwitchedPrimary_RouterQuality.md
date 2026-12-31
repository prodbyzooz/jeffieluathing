> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramClientSwitchedPrimary_RouterQuality"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramClientSwitchedPrimary\_RouterQuality

Protobuf message in module `steamdatagram_messages_sdr`.

## Summary

- Kind: `message`
- Module: `steamdatagram_messages_sdr`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `front_ping` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `back_ping` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seconds_until_down` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramClientSwitchedPrimary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary) | `from_quality_now` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramClientSwitchedPrimary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary) | `to_quality_now` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramClientSwitchedPrimary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary) | `from_quality_then` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramClientSwitchedPrimary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary) | `to_quality_then` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramClientSwitchedPrimary\_RouterQuality](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary_RouterQuality) | class | differs |

