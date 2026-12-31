> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSource2Metrics_MatchPerfSummary_Notification"
navbar: dynamic
asidebar: hide
---
# CSource2Metrics\_MatchPerfSummary\_Notification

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
| `appid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `game_mode` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `server_build_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_popid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_profile` | [CMsgSource2VProfLiteReport](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReport)? | - | - | - | - |
| `clients` | [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client)\[\] | - | - | - | - |
| `map` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CSource2Metrics\_MatchPerfSummary\_Notification](/deadlock/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification) | class | differs |

