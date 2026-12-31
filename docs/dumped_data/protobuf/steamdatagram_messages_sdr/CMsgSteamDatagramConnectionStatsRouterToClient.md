> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramConnectionStatsRouterToClient"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramConnectionStatsRouterToClient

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
| `seconds_until_shutdown` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `migrate_request_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `migrate_request_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `scoring_penalty_relay_cluster` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ack_relay` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `legacy_ack_e2e` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seq_num_r2c` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seq_num_e2e` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramConnectionStatsRouterToClient](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionStatsRouterToClient) | class | differs |

