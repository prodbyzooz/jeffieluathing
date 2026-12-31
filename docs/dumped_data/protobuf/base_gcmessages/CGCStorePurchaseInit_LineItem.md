> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGCStorePurchaseInit_LineItem"
navbar: dynamic
asidebar: hide
---
# CGCStorePurchaseInit\_LineItem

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
| `item_def_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quantity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cost_in_local_currency` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `purchase_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `supplemental_data` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCStorePurchaseInit](/cs2/dumped_data/protobuf/base_gcmessages/CMsgGCStorePurchaseInit) | `line_items` | base\_gcmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | base\_gcmessages | [CGCStorePurchaseInit\_LineItem](/deadlock/dumped_data/protobuf/base_gcmessages/CGCStorePurchaseInit_LineItem) | class | differs |

