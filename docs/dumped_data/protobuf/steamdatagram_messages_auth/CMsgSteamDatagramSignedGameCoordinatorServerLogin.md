> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramSignedGameCoordinatorServerLogin"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramSignedGameCoordinatorServerLogin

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
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |
| `login` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `signature` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_auth | [CMsgSteamDatagramSignedGameCoordinatorServerLogin](/deadlock/dumped_data/protobuf/steamdatagram_messages_auth/CMsgSteamDatagramSignedGameCoordinatorServerLogin) | class | differs |

