> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_WatchInfoUsers"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_WatchInfoUsers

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
| `request_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `account_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `watchable_match_infos` | [WatchableMatchInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/WatchableMatchInfo)\[\] | - | - | - | - |
| `extended_timeout` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

