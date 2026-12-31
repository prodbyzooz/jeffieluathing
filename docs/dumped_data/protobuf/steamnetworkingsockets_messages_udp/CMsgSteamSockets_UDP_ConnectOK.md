> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamSockets_UDP_ConnectOK"
navbar: dynamic
asidebar: hide
---
# CMsgSteamSockets\_UDP\_ConnectOK

Protobuf message in module `steamnetworkingsockets_messages_udp`.

## Summary

- Kind: `message`
- Module: `steamnetworkingsockets_messages_udp`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `client_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `your_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `delay_time_usec` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `crypt` | [CMsgSteamDatagramSessionCryptInfoSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfoSigned)? | - | - | - | - |
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |
| `identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_server_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_identity_binary` | [CMsgSteamNetworkingIdentityLegacyBinary](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamNetworkingIdentityLegacyBinary)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages\_udp | [CMsgSteamSockets\_UDP\_ConnectOK](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectOK) | class | differs |

