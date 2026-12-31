> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramRelayAuthTicket"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramRelayAuthTicket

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
| `time_expiry` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `authorized_client_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gameserver_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `authorized_public_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gameserver_address` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `app_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `virtual_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `extra_fields` | [CMsgSteamDatagramRelayAuthTicket\_ExtraField](/cs2/dumped_data/protobuf/steamdatagram_messages_auth/CMsgSteamDatagramRelayAuthTicket_ExtraField)\[\] | - | - | - | - |
| `legacy_authorized_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_gameserver_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_gameserver_pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_authorized_client_identity_binary` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_gameserver_identity_binary` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_auth | [CMsgSteamDatagramRelayAuthTicket](/deadlock/dumped_data/protobuf/steamdatagram_messages_auth/CMsgSteamDatagramRelayAuthTicket) | class | differs |

