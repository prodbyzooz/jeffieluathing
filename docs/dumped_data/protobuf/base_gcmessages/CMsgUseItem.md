> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgUseItem"
navbar: dynamic
asidebar: hide
---
# CMsgUseItem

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
| `item_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `target_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gift__potential_targets` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `initiator_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | econ\_gcmessages | [CMsgUseItem](/deadlock/dumped_data/protobuf/econ_gcmessages/CMsgUseItem) | class | differs |

