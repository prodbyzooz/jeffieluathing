> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSerializedSOCache_Cache"
navbar: dynamic
asidebar: hide
---
# CMsgSerializedSOCache\_Cache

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
| `versions` | [CMsgSerializedSOCache\_Cache\_Version](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSerializedSOCache_Cache_Version)\[\] | - | - | - | - |
| `type_caches` | [CMsgSerializedSOCache\_TypeCache](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSerializedSOCache_TypeCache)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSerializedSOCache](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSerializedSOCache) | `caches` | gcsdk\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgSerializedSOCache\_Cache](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgSerializedSOCache_Cache) | class | differs |

