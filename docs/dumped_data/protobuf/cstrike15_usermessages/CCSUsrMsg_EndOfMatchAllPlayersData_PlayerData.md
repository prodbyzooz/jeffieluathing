> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_EndOfMatchAllPlayersData_PlayerData"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_EndOfMatchAllPlayersData\_PlayerData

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
| `slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `xuid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `teamnumber` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `nomination` | [CCSUsrMsg\_EndOfMatchAllPlayersData\_Accolade](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_EndOfMatchAllPlayersData_Accolade)? | - | - | - | - |
| `items` | [CEconItemPreviewDataBlock](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CEconItemPreviewDataBlock)\[\] | - | - | - | - |
| `playercolor` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `isbot` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_EndOfMatchAllPlayersData](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_EndOfMatchAllPlayersData) | `allplayerdata` | cstrike15\_usermessages | - |

