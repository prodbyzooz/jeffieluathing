> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgConnectionStatus"
navbar: dynamic
asidebar: hide
---
# CMsgConnectionStatus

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
| `status` | [protobuf.GCConnectionStatus](/cs2/dumped_data/protobuf/gcsdk_gcmessages/protobuf.GCConnectionStatus)? | - | - | - | - |
| `client_session_need` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `queue_position` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `queue_size` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `wait_seconds` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `estimated_wait_seconds_remaining` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgConnectionStatus](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgConnectionStatus) | class | differs |

