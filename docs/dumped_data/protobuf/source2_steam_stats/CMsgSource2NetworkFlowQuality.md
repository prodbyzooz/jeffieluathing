> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource2NetworkFlowQuality"
navbar: dynamic
asidebar: hide
---
# CMsgSource2NetworkFlowQuality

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
| `duration` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `bytes_total` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `bytes_total_reliable` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `bytes_total_voice` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `bytes_sec_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `bytes_sec_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enginemsgs_total` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enginemsgs_sec_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `enginemsgs_sec_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_total` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_dropped` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_outoforder` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_exceeds_mtu` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_uncompressed_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_uncompressed_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_uncompressed_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_size_uncompressed_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_msgs_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_msgs_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_msgs_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframes_msgs_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_total` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_good` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_good_almost_late` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_fixed_dropped` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_fixed_late` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_bad_dropped` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_bad_late` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ticks_bad_other` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_missrate_samples_total` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_missrate_samples_perfect` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_missrate_samples_perfectnet` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_missratenet_p75_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_missratenet_p95_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick_missratenet_p99_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recvmargin_p1` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recvmargin_p5` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recvmargin_p25` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recvmargin_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recvmargin_p75` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `recvmargin_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframe_jitter_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `netframe_jitter_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `interval_peakjitter_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `interval_peakjitter_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packet_misdelivery_rate_p50_x4` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packet_misdelivery_rate_p95_x4` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `net_ping_p5` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `net_ping_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `net_ping_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_avg_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_avg_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_avg_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `msgproc_usec_avg_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `queuedmsgs_p50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `queuedmsgs_p95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `queuedmsgs_p99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `queuedmsgs_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCLCMsg\_Diagnostic](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_Diagnostic) | `downstream_flow` | netmessages | - |
| [CCLCMsg\_Diagnostic](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_Diagnostic) | `upstream_flow` | netmessages | - |
| [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client) | `downstream_flow` | source2\_steam\_stats | - |
| [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client) | `upstream_flow` | source2\_steam\_stats | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CMsgSource2NetworkFlowQuality](/deadlock/dumped_data/protobuf/source2_steam_stats/CMsgSource2NetworkFlowQuality) | class | differs |

