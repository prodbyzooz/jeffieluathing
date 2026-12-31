> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayerRankingInfo"
navbar: dynamic
asidebar: hide
---
# PlayerRankingInfo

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
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `wins` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_change` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `rank_type_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tv_control` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_window_stats` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `leaderboard_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `rank_if_win` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_if_lose` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_if_tie` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `per_map_rank` | [PlayerRankingInfo\_PerMapRank](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerRankingInfo_PerMapRank)\[\] | - | - | - | - |
| `leaderboard_name_status` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `highest_rank` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_expiry` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_ClientGCRankUpdate](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_ClientGCRankUpdate) | `rankings` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `ranking` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientHello) | `rankings` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve) | `rankings` | cstrike15\_gcmessages | - |

