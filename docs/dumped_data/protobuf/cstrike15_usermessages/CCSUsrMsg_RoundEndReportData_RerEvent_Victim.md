> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_RoundEndReportData_RerEvent_Victim"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_RoundEndReportData\_RerEvent\_Victim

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
| `team_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `playerslot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `xuid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `color` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `is_bot` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_dead` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_RoundEndReportData\_RerEvent](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_RoundEndReportData_RerEvent) | `victim_data` | cstrike15\_usermessages | - |

