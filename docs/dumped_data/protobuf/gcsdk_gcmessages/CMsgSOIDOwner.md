> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSOIDOwner"
navbar: dynamic
asidebar: hide
---
# CMsgSOIDOwner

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
| `type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSOCacheHaveVersion](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheHaveVersion) | `soid` | gcsdk\_gcmessages | - |
| [CMsgSOCacheSubscribed](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheSubscribed) | `owner_soid` | gcsdk\_gcmessages | - |
| [CMsgSOCacheSubscriptionCheck](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheSubscriptionCheck) | `owner_soid` | gcsdk\_gcmessages | - |
| [CMsgSOCacheSubscriptionRefresh](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheSubscriptionRefresh) | `owner_soid` | gcsdk\_gcmessages | - |
| [CMsgSOCacheUnsubscribed](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheUnsubscribed) | `owner_soid` | gcsdk\_gcmessages | - |
| [CMsgSOMultipleObjects](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOMultipleObjects) | `owner_soid` | gcsdk\_gcmessages | - |
| [CMsgSOSingleObject](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOSingleObject) | `owner_soid` | gcsdk\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgSOIDOwner](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOIDOwner) | class | differs |

