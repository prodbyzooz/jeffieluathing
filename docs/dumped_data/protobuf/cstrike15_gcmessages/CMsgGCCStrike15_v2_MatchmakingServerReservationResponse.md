> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchmakingServerReservationResponse"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchmakingServerReservationResponse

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
| `reservationid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reservation` | [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve)? | - | - | - | - |
| `map` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gc_reservation_sent` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_info` | [ServerHltvInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/ServerHltvInfo)? | - | - | - | - |
| `reward_player_accounts` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `idle_player_accounts` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `reward_item_attr_def_idx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reward_item_attr_value` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reward_item_attr_reward_idx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reward_drop_list` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tournament_tag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_steamdatagram_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `steamdatagram_routing` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `test_token` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `system_load` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cpus_online` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchEndRunRewardDrops](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchEndRunRewardDrops) | `serverinfo` | cstrike15\_gcmessages | - |

