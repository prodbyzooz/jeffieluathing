> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramConnectRequest"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramConnectRequest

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
| `connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `my_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_est_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `virtual_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gameserver_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `crypt` | [CMsgSteamDatagramSessionCryptInfoSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfoSigned)? | - | - | - | - |
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |
| `routing_secret` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_client_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramConnectRequest](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectRequest) | class | differs |

