> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamNetworkingP2PRendezvous"
navbar: dynamic
asidebar: hide
---
# CMsgSteamNetworkingP2PRendezvous

Protobuf message in module `steamnetworkingsockets_messages`.

## Summary

- Kind: `message`
- Module: `steamnetworkingsockets_messages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `from_identity` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `from_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `to_identity` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `to_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sdr_routes` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ack_peer_routes_revision` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ice_enabled` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `hosted_server_ticket` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `connect_request` | [CMsgSteamNetworkingP2PRendezvous\_ConnectRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectRequest)? | - | - | - | - |
| `connect_ok` | [CMsgSteamNetworkingP2PRendezvous\_ConnectOK](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectOK)? | - | - | - | - |
| `connection_closed` | [CMsgSteamNetworkingP2PRendezvous\_ConnectionClosed](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectionClosed)? | - | - | - | - |
| `ack_reliable_msg` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `first_reliable_msg` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reliable_messages` | [CMsgSteamNetworkingP2PRendezvous\_ReliableMessage](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ReliableMessage)\[\] | - | - | - | - |
| `application_messages` | [CMsgSteamNetworkingP2PRendezvous\_ApplicationMessage](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ApplicationMessage)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamNetworkingP2PRendezvous](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous) | class | differs |

