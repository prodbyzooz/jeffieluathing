> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource2VProfLiteReportItem"
navbar: dynamic
asidebar: hide
---
# CMsgSource2VProfLiteReportItem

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
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `active_samples` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `active_samples_1secmax` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_max` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_avg_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_p50_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_p99_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_avg_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_p50_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_p99_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_avg_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_p50_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_p95_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_p99_active` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_avg_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_p50_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_p95_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `usec_1secmax_p99_all` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSource2VProfLiteReport](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReport) | `total` | source2\_steam\_stats | - |
| [CMsgSource2VProfLiteReport](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReport) | `items` | source2\_steam\_stats | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CMsgSource2VProfLiteReportItem](/deadlock/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReportItem) | class | differs |

