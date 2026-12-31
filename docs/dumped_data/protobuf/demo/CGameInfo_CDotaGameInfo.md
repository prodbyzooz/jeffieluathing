> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameInfo_CDotaGameInfo"
navbar: dynamic
asidebar: hide
---
# CGameInfo\_CDotaGameInfo

Protobuf message in module `demo`.

## Summary

- Kind: `message`
- Module: `demo`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `match_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_mode` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_winner` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_info` | [CGameInfo\_CDotaGameInfo\_CPlayerInfo](/cs2/dumped_data/protobuf/demo/CGameInfo_CDotaGameInfo_CPlayerInfo)\[\] | - | - | - | - |
| `leagueid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `picks_bans` | [CGameInfo\_CDotaGameInfo\_CHeroSelectEvent](/cs2/dumped_data/protobuf/demo/CGameInfo_CDotaGameInfo_CHeroSelectEvent)\[\] | - | - | - | - |
| `radiant_team_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dire_team_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `radiant_team_tag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `dire_team_tag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `end_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameInfo](/cs2/dumped_data/protobuf/demo/CGameInfo) | `dota` | demo | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | demo | [CGameInfo\_CDotaGameInfo](/deadlock/dumped_data/protobuf/demo/CGameInfo_CDotaGameInfo) | class | differs |

