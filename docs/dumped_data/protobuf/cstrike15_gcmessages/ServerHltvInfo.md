> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ServerHltvInfo"
navbar: dynamic
asidebar: hide
---
# ServerHltvInfo

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `tv_udp_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_watch_key` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_slots` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_clients` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_proxies` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_mapgroup` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `game_map` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `tv_master_steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_local_slots` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_local_clients` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_local_proxies` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_relay_slots` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_relay_clients` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_relay_proxies` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_relay_address` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_relay_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_relay_steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingServerReservationResponse](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingServerReservationResponse) | `tv_info` | cstrike15\_gcmessages | - |

