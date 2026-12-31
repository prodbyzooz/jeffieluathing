> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_CommunityPreferences"
navbar: dynamic
asidebar: hide
---
# CPlayer\_CommunityPreferences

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
| `hide_adult_content_violence` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `hide_adult_content_sex` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `parenthesize_nicknames` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `timestamp_updated` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_GetCommunityPreferences\_Response](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_GetCommunityPreferences_Response) | `preferences` | steammessages\_player.steamworkssdk | - |
| [CPlayer\_SetCommunityPreferences\_Request](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_SetCommunityPreferences_Request) | `preferences` | steammessages\_player.steamworkssdk | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_player.steamworkssdk | [CPlayer\_CommunityPreferences](/deadlock/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_CommunityPreferences) | class | differs |

