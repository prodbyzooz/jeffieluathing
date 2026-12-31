> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_IncomingInviteMutualFriendList"
navbar: dynamic
asidebar: hide
---
# CPlayer\_IncomingInviteMutualFriendList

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
| `mutual_friend_account_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_GetMutualFriendsForIncomingInvites\_Response](/cs2/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_GetMutualFriendsForIncomingInvites_Response) | `incoming_invite_mutual_friends_lists` | steammessages\_player.steamworkssdk | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_player.steamworkssdk | [CPlayer\_IncomingInviteMutualFriendList](/deadlock/dumped_data/protobuf/steammessages_player.steamworkssdk/CPlayer_IncomingInviteMutualFriendList) | class | differs |

