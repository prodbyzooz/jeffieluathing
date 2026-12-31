> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_RoundEndReportData_RerEvent"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_RoundEndReportData\_RerEvent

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
| `timestamp` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `terrorist_odds` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ct_alive` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `t_alive` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `victim_data` | [CCSUsrMsg\_RoundEndReportData\_RerEvent\_Victim](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_RoundEndReportData_RerEvent_Victim)? | - | - | - | - |
| `objective_data` | [CCSUsrMsg\_RoundEndReportData\_RerEvent\_Objective](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_RoundEndReportData_RerEvent_Objective)? | - | - | - | - |
| `all_damage_data` | [CCSUsrMsg\_RoundEndReportData\_RerEvent\_Damage](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_RoundEndReportData_RerEvent_Damage)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_RoundEndReportData](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_RoundEndReportData) | `all_rer_event_data` | cstrike15\_usermessages | - |

