> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgServerHello"
navbar: dynamic
asidebar: hide
---
# CMsgServerHello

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
| `version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `socache_have_versions` | [CMsgSOCacheHaveVersion](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheHaveVersion)\[\] | - | - | - | - |
| `legacy_client_session_need` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_launcher` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_steamdatagram_routing` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `required_internal_addr` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `steamdatagram_login` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `socache_control` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

