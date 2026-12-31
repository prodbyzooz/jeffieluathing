> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DeepPlayerStatsEntry"
navbar: dynamic
asidebar: hide
---
# DeepPlayerStatsEntry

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
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mm_game_mode` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mapid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `b_starting_ct` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `match_outcome` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rounds_won` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rounds_lost` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `stat_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `stat_deaths` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `stat_mvps` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_kills` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_headshots` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_2ks` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_3ks` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enemy_4ks` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `total_damage` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `engagements_entry_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `engagements_entry_wins` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `engagements_1v1_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `engagements_1v1_wins` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `engagements_1v2_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `engagements_1v2_wins` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `utility_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `utility_success` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flash_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flash_success` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `mates` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_ClientDeepStats\_DeepStatsMatch](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_ClientDeepStats_DeepStatsMatch) | `player` | cstrike15\_gcmessages | - |

