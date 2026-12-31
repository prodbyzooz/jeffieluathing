> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamNetworkingIdentityLegacyBinary"
navbar: dynamic
asidebar: hide
---
# CMsgSteamNetworkingIdentityLegacyBinary

Protobuf message in module `steamnetworkingsockets_messages_certs`.

## Summary

- Kind: `message`
- Module: `steamnetworkingsockets_messages_certs`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `generic_bytes` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `generic_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ipv6_and_port` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramConnectionClosed](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectionClosed) | `legacy_from_identity_binary` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramCertificate](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificate) | `legacy_identity_binary` | steamnetworkingsockets\_messages\_certs | - |
| [CMsgSteamSockets\_UDP\_ConnectOK](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectOK) | `legacy_identity_binary` | steamnetworkingsockets\_messages\_udp | - |
| [CMsgSteamSockets\_UDP\_ConnectRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectRequest) | `legacy_identity_binary` | steamnetworkingsockets\_messages\_udp | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages\_certs | [CMsgSteamNetworkingIdentityLegacyBinary](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamNetworkingIdentityLegacyBinary) | class | differs |

