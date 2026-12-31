> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramSessionCryptInfoSigned"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramSessionCryptInfoSigned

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
| `info` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `signature` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramConnectOK](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectOK) | `crypt` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamDatagramConnectRequest](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectRequest) | `crypt` | steamdatagram\_messages\_sdr | - |
| [CMsgSteamNetworkingP2PRendezvous\_ConnectOK](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectOK) | `crypt` | steamnetworkingsockets\_messages | - |
| [CMsgSteamNetworkingP2PRendezvous\_ConnectRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ConnectRequest) | `crypt` | steamnetworkingsockets\_messages | - |
| [CMsgSteamSockets\_UDP\_ConnectOK](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectOK) | `crypt` | steamnetworkingsockets\_messages\_udp | - |
| [CMsgSteamSockets\_UDP\_ConnectRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_udp/CMsgSteamSockets_UDP_ConnectRequest) | `crypt` | steamnetworkingsockets\_messages\_udp | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamDatagramSessionCryptInfoSigned](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfoSigned) | class | differs |

