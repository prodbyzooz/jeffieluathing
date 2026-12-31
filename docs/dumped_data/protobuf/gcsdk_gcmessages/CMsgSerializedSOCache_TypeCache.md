> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSerializedSOCache_TypeCache"
navbar: dynamic
asidebar: hide
---
# CMsgSerializedSOCache\_TypeCache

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
| `objects` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |
| `service_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSerializedSOCache\_Cache](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSerializedSOCache_Cache) | `type_caches` | gcsdk\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgSerializedSOCache\_TypeCache](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgSerializedSOCache_TypeCache) | class | differs |

