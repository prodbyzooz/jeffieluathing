> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramCertificate"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramCertificate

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
| `key_type` | [protobuf.CMsgSteamDatagramCertificate\_EKeyType](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/protobuf.CMsgSteamDatagramCertificate_EKeyType)? | - | - | - | - |
| `key_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_identity_binary` | [CMsgSteamNetworkingIdentityLegacyBinary](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamNetworkingIdentityLegacyBinary)? | - | - | - | - |
| `identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gameserver_datacenter_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `time_created` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `time_expiry` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `app_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `ip_addresses` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramCertificateRequest](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateRequest) | `cert` | steamnetworkingsockets\_messages\_certs | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages\_certs | [CMsgSteamDatagramCertificate](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificate) | class | differs |

