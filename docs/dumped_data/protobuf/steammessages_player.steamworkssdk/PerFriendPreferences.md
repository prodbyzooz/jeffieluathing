> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PerFriendPreferences"
navbar: dynamic
asidebar: hide
---
# PerFriendPreferences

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
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `nickname` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `notifications_showingame` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |
| `notifications_showonline` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |
| `notifications_showmessages` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |
| `sounds_showingame` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |
| `sounds_showonline` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |
| `sounds_showmessages` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |
| `notifications_sendmobile` | [protobuf.ENotificationSetting](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/protobuf.ENotificationSetting)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_GetPerFriendPreferences\_Response](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_GetPerFriendPreferences_Response) | `preferences` | steammessages\_player.steamworkssdk | - |
| [CPlayer\_SetPerFriendPreferences\_Request](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_SetPerFriendPreferences_Request) | `preferences` | steammessages\_player.steamworkssdk | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_player.steamworkssdk | [PerFriendPreferences](/deadlock/dumped_data/protobuf/steammessages_player.steamworkssdk/PerFriendPreferences) | class | differs |

