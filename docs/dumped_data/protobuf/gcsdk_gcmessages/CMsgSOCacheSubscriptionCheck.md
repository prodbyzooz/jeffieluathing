> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSOCacheSubscriptionCheck"
navbar: dynamic
asidebar: hide
---
# CMsgSOCacheSubscriptionCheck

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
| `owner_soid` | [CMsgSOIDOwner](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOIDOwner)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgLegacySource1ClientWelcome](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgLegacySource1ClientWelcome) | `uptodate_subscribed_caches` | cstrike15\_gcmessages | - |
| [CMsgClientWelcome](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CMsgClientWelcome) | `uptodate_subscribed_caches` | gcsdk\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CMsgSOCacheSubscriptionCheck](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CMsgSOCacheSubscriptionCheck) | class | differs |

