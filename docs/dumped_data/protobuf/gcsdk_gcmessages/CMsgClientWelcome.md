> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgClientWelcome"
navbar: dynamic
asidebar: hide
---
# CMsgClientWelcome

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
| `game_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `outofdate_subscribed_caches` | [CMsgSOCacheSubscribed](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheSubscribed)\[\] | - | - | - | - |
| `uptodate_subscribed_caches` | [CMsgSOCacheSubscriptionCheck](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheSubscriptionCheck)\[\] | - | - | - | - |
| `location` | [CMsgClientWelcome\_Location](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgClientWelcome_Location)? | - | - | - | - |
| `game_data2` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `rtime32_gc_welcome_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `currency` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `balance` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `balance_url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `txn_country_code` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgClientWelcome](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgClientWelcome) | class | differs |

