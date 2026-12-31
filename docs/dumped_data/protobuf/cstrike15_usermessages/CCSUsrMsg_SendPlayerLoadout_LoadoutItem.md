> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSUsrMsg_SendPlayerLoadout_LoadoutItem"
navbar: dynamic
asidebar: hide
---
# CCSUsrMsg\_SendPlayerLoadout\_LoadoutItem

Protobuf message in module `cstrike15_usermessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_usermessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `econ_item` | [CEconItemPreviewDataBlock](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CEconItemPreviewDataBlock)? | - | - | - | - |
| `team` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `slot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_SendPlayerLoadout](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_SendPlayerLoadout) | `loadout` | cstrike15\_usermessages | - |

