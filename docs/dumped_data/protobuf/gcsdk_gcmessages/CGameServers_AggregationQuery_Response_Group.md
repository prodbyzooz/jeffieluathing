> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameServers_AggregationQuery_Response_Group"
navbar: dynamic
asidebar: hide
---
# CGameServers\_AggregationQuery\_Response\_Group

Protobuf message in module `gcsdk_gcmessages`.

## Summary

- Kind: `message`
- Module: `gcsdk_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `group_values` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |
| `servers_empty` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `servers_full` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `servers_total` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `players_humans` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `players_bots` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_capacity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameServers\_AggregationQuery\_Response](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CGameServers_AggregationQuery_Response) | `groups` | gcsdk\_gcmessages | - |

