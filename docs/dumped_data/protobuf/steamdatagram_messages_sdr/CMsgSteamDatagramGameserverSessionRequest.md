> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramGameserverSessionRequest"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramGameserverSessionRequest

Protobuf message in module `steamdatagram_messages_sdr`.

## Summary

- Kind: `message`
- Module: `steamdatagram_messages_sdr`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `ticket` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `challenge_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `challenge` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `network_config_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `protocol_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `platform` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `build` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `dev_gameserver_identity` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `dev_client_cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramGameserverSessionRequest](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverSessionRequest) | class | differs |

