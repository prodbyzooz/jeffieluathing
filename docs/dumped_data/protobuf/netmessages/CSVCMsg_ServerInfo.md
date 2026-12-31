> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_ServerInfo"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_ServerInfo

Protobuf message in module `netmessages`.

## Summary

- Kind: `message`
- Module: `netmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `protocol` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `is_dedicated` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_hltv` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `c_os` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `max_clients` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `max_classes` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_interval` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `game_dir` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `map_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `sky_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `host_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `addon_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `game_session_config` | [CSVCMsg\_GameSessionConfiguration](/cs2/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameSessionConfiguration)? | - | - | - | - |
| `game_session_manifest` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_ServerInfo](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_ServerInfo) | class | differs |

