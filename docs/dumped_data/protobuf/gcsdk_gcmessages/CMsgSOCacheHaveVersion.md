> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSOCacheHaveVersion"
navbar: dynamic
asidebar: hide
---
# CMsgSOCacheHaveVersion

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
| `soid` | [CMsgSOIDOwner](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOIDOwner)? | - | - | - | - |
| `version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgClientHello](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgClientHello) | `socache_have_versions` | gcsdk\_gcmessages | - |
| [CMsgServerHello](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgServerHello) | `socache_have_versions` | gcsdk\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgSOCacheHaveVersion](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheHaveVersion) | class | differs |

