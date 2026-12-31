> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCBannedWordListResponse"
navbar: dynamic
asidebar: hide
---
# CMsgGCBannedWordListResponse

Protobuf message in module `base_gcmessages`.

## Summary

- Kind: `message`
- Module: `base_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `ban_list_group_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `word_list` | [CMsgGCBannedWord](/cs2/dumped_data/protobuf/base_gcmessages/CMsgGCBannedWord)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCToGCBannedWordListBroadcast](/cs2/dumped_data/protobuf/base_gcmessages/CMsgGCToGCBannedWordListBroadcast) | `broadcast` | base\_gcmessages | - |

