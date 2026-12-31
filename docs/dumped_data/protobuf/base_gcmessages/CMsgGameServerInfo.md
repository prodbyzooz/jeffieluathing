> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGameServerInfo"
navbar: dynamic
asidebar: hide
---
# CMsgGameServerInfo

Protobuf message in module `base_gcmessages`.

## Summary

- Kind: `message`
- Module: `base_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `server_public_ip_addr` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_private_ip_addr` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_tv_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_key` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `server_hibernation` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `server_type` | [protobuf.CMsgGameServerInfo\_ServerType](/cs2/dumped_data/protobuf/base_gcmessages/protobuf.CMsgGameServerInfo_ServerType)? | - | - | - | - |
| `server_region` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_loadavg` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `server_tv_broadcast_time` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `server_game_time` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `server_relay_connected_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relay_slots_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relays_connected` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relay_clients_connected` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `relayed_game_server_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `parent_relay_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_secret_code` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

