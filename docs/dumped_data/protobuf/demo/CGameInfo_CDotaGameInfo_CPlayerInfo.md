> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameInfo_CDotaGameInfo_CPlayerInfo"
navbar: dynamic
asidebar: hide
---
# CGameInfo\_CDotaGameInfo\_CPlayerInfo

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
| `hero_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `player_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `is_fake_client` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_team` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameInfo\_CDotaGameInfo](/cs2/dumped_data/protobuf/demo/CGameInfo_CDotaGameInfo) | `player_info` | demo | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | demo | [CGameInfo\_CDotaGameInfo\_CPlayerInfo](/deadlock/dumped_data/protobuf/demo/CGameInfo_CDotaGameInfo_CPlayerInfo) | class | differs |

