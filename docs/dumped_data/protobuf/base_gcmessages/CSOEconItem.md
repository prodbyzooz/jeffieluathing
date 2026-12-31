> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSOEconItem"
navbar: dynamic
asidebar: hide
---
# CSOEconItem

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
| `id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `inventory` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `def_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quantity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `origin` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `custom_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `custom_desc` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `attribute` | [CSOEconItemAttribute](/cs2/dumped_data/protobuf/base_gcmessages/CSOEconItemAttribute)\[\] | - | - | - | - |
| `interior_item` | [CSOEconItem](/cs2/dumped_data/protobuf/base_gcmessages/CSOEconItem)? | - | - | - | - |
| `in_use` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `style` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `original_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `equipped_state` | [CSOEconItemEquipped](/cs2/dumped_data/protobuf/base_gcmessages/CSOEconItemEquipped)\[\] | - | - | - | - |
| `rarity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | base\_gcmessages | [CSOEconItem](/deadlock/dumped_data/protobuf/base_gcmessages/CSOEconItem) | class | differs |

