> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramGameserverPingRequestBody"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramGameserverPingRequestBody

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
| `relay_popid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `your_public_ip` | [CMsgSteamNetworkingIPAddress](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamNetworkingIPAddress)? | - | - | - | - |
| `your_public_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relay_unix_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `routing_secret` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `my_ips` | [CMsgSteamNetworkingIPAddress](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamNetworkingIPAddress)\[\] | - | - | - | - |
| `echo` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramGameserverPingRequestBody](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverPingRequestBody) | class | differs |

