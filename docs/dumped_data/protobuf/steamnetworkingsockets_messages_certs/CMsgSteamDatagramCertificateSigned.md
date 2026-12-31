> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramCertificateSigned"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramCertificateSigned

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
| `cert` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ca_key_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ca_signature` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `private_key_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramSignedGameCoordinatorServerLogin](/cs2/dumped_data/protobuf/steamdatagram_messages_auth/CMsgSteamDatagramSignedGameCoordinatorServerLogin) | `cert` | steamdatagram\_messages\_auth | - |
| [CMsgSteamDatagramSignedRelayAuthTicket](/cs2/dumped_data/protobuf/steamdatagram_messages_auth/CMsgSteamDatagramSignedRelayAuthTicket) | `certs` | steamdatagram\_messages\_auth | - |
| [CMsgSteamDatagramConnectOK](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectOK) | `cert` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectRequest](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectRequest) | `cert` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramGameserverPingRequestEnvelope](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverPingRequestEnvelope) | `cert` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramGameserverSessionRequest](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverSessionRequest) | `dev_client_cert` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramP2PSessionRequest](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PSessionRequest) | `cert` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramSignedMessageGeneric](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramSignedMessageGeneric) | `cert` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamNetworkingP2PRendezvous\_ConnectOK](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectOK) | `cert` | steamnetworkingsockets\_messages | - |
| [CMsgSteamNetworkingP2PRendezvous\_ConnectRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectRequest) | `cert` | steamnetworkingsockets\_messages | - |
| [CMsgSteamSockets\_UDP\_ConnectOK](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectOK) | `cert` | steamnetworkingsockets\_messages\_udp | - |
| [CMsgSteamSockets\_UDP\_ConnectRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectRequest) | `cert` | steamnetworkingsockets\_messages\_udp | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages\_certs | [CMsgSteamDatagramCertificateSigned](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned) | class | differs |

