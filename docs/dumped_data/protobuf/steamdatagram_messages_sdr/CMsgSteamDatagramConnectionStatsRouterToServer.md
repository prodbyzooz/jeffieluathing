> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramConnectionStatsRouterToServer"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramConnectionStatsRouterToServer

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
| `quality_relay` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `quality_e2e` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `ack_relay` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `legacy_ack_e2e` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seq_num_r2s` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seq_num_e2e` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_client_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `routing_secret` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramConnectionStatsRouterToServer](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsRouterToServer) | class | differs |

