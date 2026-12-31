> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamNetworkingP2PRendezvous_ConnectOK"
navbar: dynamic
asidebar: hide
---
# CMsgSteamNetworkingP2PRendezvous\_ConnectOK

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

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamNetworkingP2PRendezvous](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous) | `connect_ok` | steamnetworkingsockets\_messages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamNetworkingP2PRendezvous\_ConnectOK](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectOK) | class | differs |

