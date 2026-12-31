> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSOItemCriteria"
navbar: dynamic
asidebar: hide
---
# CSOItemCriteria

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
| `item_level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_quality` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_level_set` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `item_quality_set` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `initial_inventory` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `initial_quantity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ignore_enabled_flag` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `conditions` | [CSOItemCriteriaCondition](/cs2/dumped_data/protobuf/base_gcmessages/CSOItemCriteriaCondition)\[\] | - | - | - | - |
| `item_rarity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `item_rarity_set` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `recent_only` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgDevNewItemRequest](/cs2/dumped_data/protobuf/base_gcmessages/CMsgDevNewItemRequest) | `criteria` | base\_gcmessages | - |
| [CSOItemRecipe](/cs2/dumped_data/protobuf/base_gcmessages/CSOItemRecipe) | `input_items_criteria` | base\_gcmessages | - |
| [CSOItemRecipe](/cs2/dumped_data/protobuf/base_gcmessages/CSOItemRecipe) | `output_items_criteria` | base\_gcmessages | - |

