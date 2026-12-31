> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MatchEndItemUpdates"
navbar: dynamic
asidebar: hide
---
# MatchEndItemUpdates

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
| `item_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_attr_defidx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_attr_delta_value` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PlayerQuestData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerQuestData) | `item_updates` | cstrike15\_gcmessages | - |

