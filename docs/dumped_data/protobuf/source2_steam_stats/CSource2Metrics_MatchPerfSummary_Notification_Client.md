> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSource2Metrics_MatchPerfSummary_Notification_Client"
navbar: dynamic
asidebar: hide
---
# CSource2Metrics\_MatchPerfSummary\_Notification\_Client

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
| `system_specs` | [CMsgSource2SystemSpecs](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2SystemSpecs)? | - | - | - | - |
| `profile` | [CMsgSource2VProfLiteReport](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReport)? | - | - | - | - |
| `build_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `downstream_flow` | [CMsgSource2NetworkFlowQuality](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2NetworkFlowQuality)? | - | - | - | - |
| `upstream_flow` | [CMsgSource2NetworkFlowQuality](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2NetworkFlowQuality)? | - | - | - | - |
| `steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `perf_samples` | [CMsgSource2PerfIntervalSample](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2PerfIntervalSample)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSource2Metrics\_MatchPerfSummary\_Notification](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification) | `clients` | source2\_steam\_stats | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/deadlock/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client) | class | differs |

