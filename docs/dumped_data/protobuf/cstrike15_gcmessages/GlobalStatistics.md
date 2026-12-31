> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "GlobalStatistics"
navbar: dynamic
asidebar: hide
---
# GlobalStatistics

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
| `players_online` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `servers_online` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `players_searching` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `servers_available` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ongoing_matches` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `search_time_avg` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `search_statistics` | [DetailedSearchStatistic](/cs2/dumped_data/protobuf/cstrike15_gcmessages/DetailedSearchStatistic)\[\] | - | - | - | - |
| `main_post_url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `required_appid_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pricesheet_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `twitch_streams_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `active_tournament_eventid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `active_survey_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rtime32_cur` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `required_appid_version2` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `global_stats` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientUpdate](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientUpdate) | `global_stats` | cstrike15\_gcmessages | - |

