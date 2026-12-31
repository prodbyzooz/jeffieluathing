> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramSignedRelayAuthTicket"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramSignedRelayAuthTicket

Protobuf message in module `steamdatagram_messages_auth`.

## Summary

- Kind: `message`
- Module: `steamdatagram_messages_auth`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `reserved_do_not_use` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticket` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `signature` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `key_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `certs` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_auth | [CMsgSteamDatagramSignedRelayAuthTicket](/deadlock/dumped_data/protobuf/steamdatagram_messages_auth/CMsgSteamDatagramSignedRelayAuthTicket) | class | differs |

