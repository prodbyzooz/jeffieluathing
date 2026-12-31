> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchmakingGC2ClientHello"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchmakingGC2ClientHello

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
| `ongoingmatch` | [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientReserve)? | - | - | - | - |
| `global_stats` | [GlobalStatistics](/cs2/dumped_data/protobuf/cstrike15_gcmessages/GlobalStatistics)? | - | - | - | - |
| `penalty_seconds` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `penalty_reason` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `vac_banned` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ranking` | [PlayerRankingInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerRankingInfo)? | - | - | - | - |
| `commendation` | [PlayerCommendationInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerCommendationInfo)? | - | - | - | - |
| `medals` | [PlayerMedalsInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerMedalsInfo)? | - | - | - | - |
| `my_current_event` | [TournamentEvent](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentEvent)? | - | - | - | - |
| `my_current_event_teams` | [TournamentTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentTeam)\[\] | - | - | - | - |
| `my_current_team` | [TournamentTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentTeam)? | - | - | - | - |
| `my_current_event_stages` | [TournamentEvent](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentEvent)\[\] | - | - | - | - |
| `survey_vote` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `activity` | [AccountActivity](/cs2/dumped_data/protobuf/cstrike15_gcmessages/AccountActivity)? | - | - | - | - |
| `player_level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_cur_xp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_xp_bonus_flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rankings` | [PlayerRankingInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerRankingInfo)\[\] | - | - | - | - |
| `owcaseid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_PlayersProfile](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_PlayersProfile) | `account_profiles` | cstrike15\_gcmessages | - |

