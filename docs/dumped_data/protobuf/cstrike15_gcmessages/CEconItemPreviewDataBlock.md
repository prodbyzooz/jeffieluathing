> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEconItemPreviewDataBlock"
navbar: dynamic
asidebar: hide
---
# CEconItemPreviewDataBlock

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `itemid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `defindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `paintindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rarity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `quality` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `paintwear` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `paintseed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `killeaterscoretype` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `killeatervalue` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `customnames` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |
| `stickers` | [CEconItemPreviewDataBlock\_Sticker](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CEconItemPreviewDataBlock_Sticker)\[\] | - | - | - | - |
| `inventory` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `origin` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `questid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dropreason` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `musicindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `petindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `keychains` | [CEconItemPreviewDataBlock\_Sticker](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CEconItemPreviewDataBlock_Sticker)\[\] | - | - | - | - |
| `style` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `variations` | [CEconItemPreviewDataBlock\_Sticker](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CEconItemPreviewDataBlock_Sticker)\[\] | - | - | - | - |
| `upgrade_level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pet_food_expiration_date` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `blobdata` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_Client2GCEconPreviewDataBlockResponse](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_Client2GCEconPreviewDataBlockResponse) | `iteminfo` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchEndRewardDropsNotification](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchEndRewardDropsNotification) | `iteminfo` | cstrike15\_gcmessages | - |
| [CMsgItemAcknowledged](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgItemAcknowledged) | `iteminfo` | cstrike15\_gcmessages | - |
| [CCSUsrMsg\_EndOfMatchAllPlayersData\_PlayerData](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_EndOfMatchAllPlayersData_PlayerData) | `items` | cstrike15\_usermessages | - |
| [CCSUsrMsg\_SendPlayerItemDrops](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_SendPlayerItemDrops) | `entity_updates` | cstrike15\_usermessages | - |
| [CCSUsrMsg\_SendPlayerItemFound](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_SendPlayerItemFound) | `iteminfo` | cstrike15\_usermessages | - |
| [CCSUsrMsg\_SendPlayerLoadout\_LoadoutItem](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_SendPlayerLoadout_LoadoutItem) | `econ_item` | cstrike15\_usermessages | - |

