> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramClientSwitchedPrimary"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramClientSwitchedPrimary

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
| `connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_router_cluster` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_active_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_active_packets_recv` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_dropped_reason` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gap_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_quality_now` | [CMsgSteamDatagramClientSwitchedPrimary\_RouterQuality](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary_RouterQuality)? | - | - | - | - |
| `to_quality_now` | [CMsgSteamDatagramClientSwitchedPrimary\_RouterQuality](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary_RouterQuality)? | - | - | - | - |
| `from_quality_then` | [CMsgSteamDatagramClientSwitchedPrimary\_RouterQuality](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary_RouterQuality)? | - | - | - | - |
| `to_quality_then` | [CMsgSteamDatagramClientSwitchedPrimary\_RouterQuality](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary_RouterQuality)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramClientSwitchedPrimary](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientSwitchedPrimary) | class | differs |

