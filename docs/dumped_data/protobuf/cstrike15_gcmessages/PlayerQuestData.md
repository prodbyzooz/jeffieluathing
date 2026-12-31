> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayerQuestData"
navbar: dynamic
asidebar: hide
---
# PlayerQuestData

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
| `quester_account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quest_item_data` | [PlayerQuestData\_QuestItemData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerQuestData_QuestItemData)\[\] | - | - | - | - |
| `xp_progress_data` | [XpProgressData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/XpProgressData)\[\] | - | - | - | - |
| `time_played` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mm_game_mode` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_updates` | [MatchEndItemUpdates](/cs2/dumped_data/protobuf/cstrike15_gcmessages/MatchEndItemUpdates)\[\] | - | - | - | - |
| `operation_points_eligible` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `userstatchanges` | [CMsgCsgoSteamUserStatChange](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgCsgoSteamUserStatChange)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGC\_ServerQuestUpdateData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGC_ServerQuestUpdateData) | `player_quest_data` | cstrike15\_gcmessages | - |

