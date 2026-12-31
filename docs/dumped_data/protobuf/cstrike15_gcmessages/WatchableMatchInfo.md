> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WatchableMatchInfo"
navbar: dynamic
asidebar: hide
---
# WatchableMatchInfo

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
| `server_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_spectators` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_watch_password` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `cl_decryptdata_key` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cl_decryptdata_key_pub` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_mapgroup` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `game_map` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `server_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reservation_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDataGCCStrike15\_v2\_MatchInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_MatchInfo) | `watchablematchinfo` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_WatchInfoUsers](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_WatchInfoUsers) | `watchable_match_infos` | cstrike15\_gcmessages | - |

