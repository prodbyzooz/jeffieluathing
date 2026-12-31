> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_GameSessionConfiguration"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_GameSessionConfiguration

Protobuf message in module `networkbasetypes`.

## Summary

- Kind: `message`
- Module: `networkbasetypes`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `is_multiplayer` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_loadsavegame` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_background_map` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_headless` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `min_client_limit` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `max_client_limit` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `max_clients` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_interval` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `hostname` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `savegamename` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `s1_mapname` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gamemode` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `server_ip_address` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `is_localonly` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `no_steam_server` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_transition` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `previouslevel` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `landmarkname` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `quantized_float_encoder_aliases` | [QuantizedFloatEncoderAlias\_t](/cs2/dumped_data/protobuf/networkbasetypes/QuantizedFloatEncoderAlias_t)\[\] | - | - | - | - |
| `max_coord` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSVCMsg\_ServerInfo](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_ServerInfo) | `game_session_config` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CSVCMsg\_GameSessionConfiguration](/deadlock/dumped_data/protobuf/networkbasetypes/CSVCMsg_GameSessionConfiguration) | class | differs |

