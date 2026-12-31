> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScoreLeaderboardData"
navbar: dynamic
asidebar: hide
---
# ScoreLeaderboardData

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
| `quest_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `accountentries` | [ScoreLeaderboardData\_AccountEntries](/cs2/dumped_data/protobuf/cstrike15_gcmessages/ScoreLeaderboardData_AccountEntries)\[\] | - | - | - | - |
| `matchentries` | [ScoreLeaderboardData\_Entry](/cs2/dumped_data/protobuf/cstrike15_gcmessages/ScoreLeaderboardData_Entry)\[\] | - | - | - | - |
| `leaderboard_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGC\_ServerQuestUpdateData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGC_ServerQuestUpdateData) | `missionlbsdata` | cstrike15\_gcmessages | - |
| [CCSUsrMsg\_ScoreLeaderboardData](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_ScoreLeaderboardData) | `data` | cstrike15\_usermessages | - |

