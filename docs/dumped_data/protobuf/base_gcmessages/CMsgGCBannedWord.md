> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCBannedWord"
navbar: dynamic
asidebar: hide
---
# CMsgGCBannedWord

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
| `word_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `word_type` | [protobuf.GC\_BannedWordType](/cs2/dumped_data/protobuf/base_gcmessages/protobuf.GC_BannedWordType)? | - | - | - | - |
| `word` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCBannedWordListResponse](/cs2/dumped_data/protobuf/base_gcmessages/CMsgGCBannedWordListResponse) | `word_list` | base\_gcmessages | - |

