> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramNoConnection"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramNoConnection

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
| `to_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_gameserver_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `to_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_from_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `end_to_end` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `not_primary_session` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `not_primary_transport` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `relay_override_active` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `quality_relay` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `quality_e2e` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `p2p_routing_summary` | [CMsgSteamDatagramP2PRoutingSummary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutingSummary)? | - | - | - | - |
| `routing_secret` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dummy_pad` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramNoConnection](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramNoConnection) | class | differs |

