> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCStorePurchaseInit"
navbar: dynamic
asidebar: hide
---
# CMsgGCStorePurchaseInit

Protobuf message in module `base_gcmessages`.

## Summary

- Kind: `message`
- Module: `base_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `country` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `language` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `currency` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `line_items` | [CGCStorePurchaseInit\_LineItem](/cs2/dumped_data/protobuf/base_gcmessages/CGCStorePurchaseInit_LineItem)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | base\_gcmessages | [CMsgGCStorePurchaseInit](/deadlock/dumped_data/protobuf/base_gcmessages/CMsgGCStorePurchaseInit) | class | differs |

