> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_GetFriendsGameplayInfo_Response_OwnGameplayInfo"
navbar: dynamic
asidebar: hide
---
# CPlayer\_GetFriendsGameplayInfo\_Response\_OwnGameplayInfo

Protobuf message in module `steammessages_player.steamworkssdk`.

## Summary

- Kind: `message`
- Module: `steammessages_player.steamworkssdk`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `minutes_played` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `minutes_played_forever` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `in_wishlist` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `owned` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_GetFriendsGameplayInfo\_Response](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_GetFriendsGameplayInfo_Response) | `your_info` | steammessages\_player.steamworkssdk | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_player.steamworkssdk | [CPlayer\_GetFriendsGameplayInfo\_Response\_OwnGameplayInfo](/deadlock/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_GetFriendsGameplayInfo_Response_OwnGameplayInfo) | class | differs |

