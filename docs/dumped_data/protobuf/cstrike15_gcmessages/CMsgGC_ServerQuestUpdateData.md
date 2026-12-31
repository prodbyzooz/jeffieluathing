> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGC_ServerQuestUpdateData"
navbar: dynamic
asidebar: hide
---
# CMsgGC\_ServerQuestUpdateData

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
| `player_quest_data` | [PlayerQuestData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerQuestData)\[\] | - | - | - | - |
| `binary_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `mm_game_mode` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `missionlbsdata` | [ScoreLeaderboardData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/ScoreLeaderboardData)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchEndRunRewardDrops](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchEndRunRewardDrops) | `match_end_quest_data` | cstrike15\_gcmessages | - |

