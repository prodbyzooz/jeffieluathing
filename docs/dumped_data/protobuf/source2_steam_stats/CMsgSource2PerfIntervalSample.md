> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource2PerfIntervalSample"
navbar: dynamic
asidebar: hide
---
# CMsgSource2PerfIntervalSample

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
| `frame_time_max_ms` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `frame_time_avg_ms` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `frame_time_min_ms` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `frame_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `frame_time_total_ms` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `tags` | [CMsgSource2PerfIntervalSample\_Tag](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2PerfIntervalSample_Tag)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCLCMsg\_Diagnostic](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_Diagnostic) | `perf_samples` | netmessages | - |
| [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client) | `perf_samples` | source2\_steam\_stats | - |

