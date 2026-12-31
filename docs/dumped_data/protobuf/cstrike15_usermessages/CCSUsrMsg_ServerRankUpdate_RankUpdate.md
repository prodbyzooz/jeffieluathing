> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_ServerRankUpdate_RankUpdate"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_ServerRankUpdate\_RankUpdate

Protobuf message in module `cstrike15_usermessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_usermessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_old` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_new` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_wins` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rank_change` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `rank_type_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_ServerRankUpdate](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_ServerRankUpdate) | `rank_update` | cstrike15\_usermessages | - |

