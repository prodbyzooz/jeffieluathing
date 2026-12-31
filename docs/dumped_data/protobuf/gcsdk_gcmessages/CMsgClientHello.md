> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgClientHello"
navbar: dynamic
asidebar: hide
---
# CMsgClientHello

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
| `client_session_need` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_launcher` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `partner_srcid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `partner_accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `partner_accountflags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `partner_accountbalance` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `steam_launcher` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgClientHello](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgClientHello) | class | differs |

