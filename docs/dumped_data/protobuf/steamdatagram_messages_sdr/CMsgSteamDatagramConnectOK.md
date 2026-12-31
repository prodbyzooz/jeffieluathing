> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramConnectOK"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramConnectOK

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
| `client_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `your_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `delay_time_usec` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gameserver_relay_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `crypt` | [CMsgSteamDatagramSessionCryptInfoSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramSessionCryptInfoSigned)? | - | - | - | - |
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramConnectOK](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramConnectOK) | class | differs |

