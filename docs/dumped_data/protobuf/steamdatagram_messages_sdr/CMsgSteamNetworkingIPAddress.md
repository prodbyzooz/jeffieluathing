> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamNetworkingIPAddress"
navbar: dynamic
asidebar: hide
---
# CMsgSteamNetworkingIPAddress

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
| `v4` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `v6` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramGameserverPingRequestBody](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverPingRequestBody) | `your_public_ip` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramGameserverPingRequestBody](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverPingRequestBody) | `my_ips` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamNetworkingIPAddress](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamNetworkingIPAddress) | class | differs |

