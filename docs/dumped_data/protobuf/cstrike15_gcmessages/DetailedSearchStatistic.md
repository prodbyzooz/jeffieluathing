> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DetailedSearchStatistic"
navbar: dynamic
asidebar: hide
---
# DetailedSearchStatistic

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `game_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `search_time_avg` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `players_searching` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [GlobalStatistics](/cs2/dumped_data/protobuf/cstrike15_gcmessages/GlobalStatistics) | `search_statistics` | cstrike15\_gcmessages | - |

