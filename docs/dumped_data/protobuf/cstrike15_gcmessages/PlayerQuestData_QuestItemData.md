> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayerQuestData_QuestItemData"
navbar: dynamic
asidebar: hide
---
# PlayerQuestData\_QuestItemData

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
| `quest_normal_points_earned` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quest_bonus_points_earned` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quest_normal_points_required` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `quest_reward_xp` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `quest_period` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quest_type` | [protobuf.QuestType](/cs2/dumped_data/protobuf/cstrike15_gcmessages/protobuf.QuestType)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PlayerQuestData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerQuestData) | `quest_item_data` | cstrike15\_gcmessages | - |

