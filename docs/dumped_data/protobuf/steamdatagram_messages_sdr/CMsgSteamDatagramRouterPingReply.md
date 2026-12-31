> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramRouterPingReply"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramRouterPingReply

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
| `client_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `latency_datacenter_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `latency_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `latency_datacenter_ids_p2p` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `latency_ping_ms_p2p` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `your_public_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `your_public_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `challenge` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seconds_until_shutdown` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_cookie` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recv_tos` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `echo_sent_tos` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sent_tos` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `echo_request_reply_tos` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `scoring_penalty_relay_cluster` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `route_exceptions` | [CMsgSteamDatagramRouterPingReply\_RouteException](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramRouterPingReply_RouteException)\[\] | - | - | - | - |
| `alt_addresses` | [CMsgSteamDatagramRouterPingReply\_AltAddress](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramRouterPingReply_AltAddress)\[\] | - | - | - | - |
| `dummy_pad` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `dummy_varint` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramRouterPingReply](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramRouterPingReply) | class | differs |

