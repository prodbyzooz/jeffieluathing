> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_RoundEndReportData_RerEvent_Damage"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_RoundEndReportData\_RerEvent\_Damage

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
| `other_playerslot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `other_xuid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `health_removed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_hits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `return_health_removed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `return_num_hits` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_RoundEndReportData\_RerEvent](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_RoundEndReportData_RerEvent) | `all_damage_data` | cstrike15\_usermessages | - |

