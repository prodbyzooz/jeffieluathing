> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSOMultipleObjects"
navbar: dynamic
asidebar: hide
---
# CMsgSOMultipleObjects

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
| `objects_modified` | [CMsgSOMultipleObjects\_SingleObject](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOMultipleObjects_SingleObject)\[\] | - | - | - | - |
| `version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `owner_soid` | [CMsgSOIDOwner](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOIDOwner)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgSOMultipleObjects](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOMultipleObjects) | class | differs |

