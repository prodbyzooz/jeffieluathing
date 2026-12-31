> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramConnectionClosed"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramConnectionClosed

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
| `from_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_from_identity_binary` | [CMsgSteamNetworkingIdentityLegacyBinary](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamNetworkingIdentityLegacyBinary)? | - | - | - | - |
| `legacy_from_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_gameserver_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `to_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `forward_target_relay_routing_token` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `forward_target_revision` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relay_mode` | [protobuf.CMsgSteamDatagramConnectionClosed\_ERelayMode](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/protobuf.CMsgSteamDatagramConnectionClosed_ERelayMode)? | - | - | - | - |
| `debug` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `reason_code` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `routing_secret` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `not_primary_session` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `not_primary_transport` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `relay_override_active` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `quality_relay` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `quality_e2e` | [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality)? | - | - | - | - |
| `p2p_routing_summary` | [CMsgSteamDatagramP2PRoutingSummary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutingSummary)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramConnectionClosed](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionClosed) | class | differs |

