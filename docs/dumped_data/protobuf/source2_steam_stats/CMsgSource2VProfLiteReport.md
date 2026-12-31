> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource2VProfLiteReport"
navbar: dynamic
asidebar: hide
---
# CMsgSource2VProfLiteReport

Protobuf message in module `source2_steam_stats`.

## Summary

- Kind: `message`
- Module: `source2_steam_stats`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `total` | [CMsgSource2VProfLiteReportItem](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReportItem)? | - | - | - | - |
| `items` | [CMsgSource2VProfLiteReportItem](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReportItem)\[\] | - | - | - | - |
| `discarded_frames` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCLCMsg\_Diagnostic](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_Diagnostic) | `vprof_report` | netmessages | - |
| [CSource2Metrics\_MatchPerfSummary\_Notification](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification) | `server_profile` | source2\_steam\_stats | - |
| [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client) | `profile` | source2\_steam\_stats | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CMsgSource2VProfLiteReport](/deadlock/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReport) | class | differs |

