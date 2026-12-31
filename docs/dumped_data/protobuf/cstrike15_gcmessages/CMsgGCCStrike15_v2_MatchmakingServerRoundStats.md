> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchmakingServerRoundStats"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchmakingServerRoundStats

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
| `round` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `kills` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `assists` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `deaths` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `scores` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `pings` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `round_result` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_result` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `team_scores` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `confirm` | [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerConfirm](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerConfirm)? | - | - | - | - |
| `reservation_stage` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_duration` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_kills` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `enemy_headshots` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `enemy_3ks` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `enemy_4ks` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `enemy_5ks` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `mvps` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `spectators_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `spectators_count_tv` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `spectators_count_lnk` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_kills_agg` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `drop_info` | [CMsgGCCStrike15\_v2\_MatchmakingServerRoundStats\_DropInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingServerRoundStats_DropInfo)? | - | - | - | - |
| `b_switched_teams` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `enemy_2ks` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `player_spawned` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `team_spawn_count` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `max_rounds` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `map_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDataGCCStrike15\_v2\_MatchInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_MatchInfo) | `roundstats_legacy` | cstrike15\_gcmessages | - |
| [CDataGCCStrike15\_v2\_MatchInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_MatchInfo) | `roundstatsall` | cstrike15\_gcmessages | - |

