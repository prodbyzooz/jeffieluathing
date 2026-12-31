> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramLinkLifetimeStats"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramLinkLifetimeStats

Protobuf message in module `steamnetworkingsockets_messages`.

## Summary

- Kind: `message`
- Module: `steamnetworkingsockets_messages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `connected_seconds` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_sent` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `kb_sent` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `kb_recv` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv_sequenced` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv_dropped` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv_out_of_order` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv_out_of_order_corrected` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv_duplicate` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_recv_lurch` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `multipath_packets_recv_sequenced` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `multipath_packets_recv_later` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `multipath_send_enabled` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_100` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_99` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_97` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_95` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_90` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_75` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_1` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_histogram_dead` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_ntile_2nd` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_ntile_5th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_ntile_25th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality_ntile_50th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_25` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_50` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_75` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_100` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_125` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_150` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_200` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_300` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_histogram_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ntile_5th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ntile_50th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ntile_75th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ntile_95th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ntile_98th` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `jitter_histogram_negligible` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `jitter_histogram_1` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `jitter_histogram_2` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `jitter_histogram_5` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `jitter_histogram_10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `jitter_histogram_20` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality) | `lifetime` | steamnetworkingsockets\_messages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamDatagramLinkLifetimeStats](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramLinkLifetimeStats) | class | differs |

