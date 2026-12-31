> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramGameserverSessionEstablished"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramGameserverSessionEstablished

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
| `gameserver_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `seconds_until_shutdown` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `seq_num_r2c` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dummy_legacy_identity_binary` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_gameserver_steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramGameserverSessionEstablished](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverSessionEstablished) | class | differs |

