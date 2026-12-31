> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamSockets_UDP_ConnectRequest"
navbar: dynamic
asidebar: hide
---
# CMsgSteamSockets\_UDP\_ConnectRequest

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
| `challenge` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `my_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_est_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `crypt` | [CMsgSteamDatagramSessionCryptInfoSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfoSigned)? | - | - | - | - |
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |
| `legacy_protocol_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_client_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_identity_binary` | [CMsgSteamNetworkingIdentityLegacyBinary](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamNetworkingIdentityLegacyBinary)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages\_udp | [CMsgSteamSockets\_UDP\_ConnectRequest](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectRequest) | class | differs |

