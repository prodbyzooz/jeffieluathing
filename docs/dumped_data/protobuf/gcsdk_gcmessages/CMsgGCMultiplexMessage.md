> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCMultiplexMessage"
navbar: dynamic
asidebar: hide
---
# CMsgGCMultiplexMessage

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
| `msgtype` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `payload` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `steamids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `replytogc` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgGCMultiplexMessage](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgGCMultiplexMessage) | class | differs |

