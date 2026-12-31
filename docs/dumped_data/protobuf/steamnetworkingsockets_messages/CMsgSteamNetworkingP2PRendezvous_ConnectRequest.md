> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamNetworkingP2PRendezvous_ConnectRequest"
navbar: dynamic
asidebar: hide
---
# CMsgSteamNetworkingP2PRendezvous\_ConnectRequest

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
| `crypt` | [CMsgSteamDatagramSessionCryptInfoSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfoSigned)? | - | - | - | - |
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |
| `to_virtual_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_virtual_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `from_fakeip` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamNetworkingP2PRendezvous](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous) | `connect_request` | steamnetworkingsockets\_messages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamNetworkingP2PRendezvous\_ConnectRequest](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectRequest) | class | differs |

