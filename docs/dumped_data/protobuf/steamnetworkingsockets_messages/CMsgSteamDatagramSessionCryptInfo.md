> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramSessionCryptInfo"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramSessionCryptInfo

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
| `key_type` | [protobuf.CMsgSteamDatagramSessionCryptInfo\_EKeyType](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/protobuf.CMsgSteamDatagramSessionCryptInfo_EKeyType)? | - | - | - | - |
| `key_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `nonce` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `protocol_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ciphers` | [protobuf.ESteamNetworkingSocketsCipher](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/protobuf.ESteamNetworkingSocketsCipher)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamDatagramSessionCryptInfo](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfo) | class | differs |

