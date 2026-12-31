> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgProtoBufHeader"
navbar: dynamic
asidebar: hide
---
# CMsgProtoBufHeader

Protobuf message in module `steammessages`.

## Summary

- Kind: `message`
- Module: `steammessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `client_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_session_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `source_app_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `job_id_source` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `job_id_target` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `target_job_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `eresult` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `error_message` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gc_msg_src` | [protobuf.GCProtoBufMsgSrc](/cs2/dumped_data/protobuf/steammessages/protobuf.GCProtoBufMsgSrc)? | - | - | - | - |
| `gc_dir_index_source` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages | [CMsgProtoBufHeader](/deadlock/dumped_data/protobuf/steammessages/CMsgProtoBufHeader) | class | differs |

