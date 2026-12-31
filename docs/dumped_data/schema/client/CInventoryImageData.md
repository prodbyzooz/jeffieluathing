> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CInventoryImageData"
navbar: dynamic
asidebar: hide
---
# CInventoryImageData

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`
- `MVDataOutlinerDetailExpr`: "name"
- `MVDataOverlayType`: 1
- `MVDataPreviewWidget`: "csgo\_inv\_image\_preview"
- `MVDataHideNodeClass`
- `MVDataOutlinerLeafNameFn`
- `MVDataOutlinerLeafColorFn`
- `MVDataOutlinerLeafDetailFn`
- `MVDataVirtualNodeFactoryFn`
- `MVDataPreLoadFixupFn`
- `MVDataPostSaveFixupFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeType` | [InventoryNodeType\_t](/cs2/dumped_data/schema/client/InventoryNodeType_t) | 0 (0x00) | - | - | `MPropertySuppressField` |
| `name` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Item Name"<br />`MPropertyReadOnly`<br />`MPropertyReadonlyExpr`: 1<br />`MPropertySuppressExpr`: "name == """ |
| `inventory_image_data` | [inv\_image\_data\_t](/cs2/dumped_data/schema/client/inv_image_data_t) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Inventory Image Data"<br />`MPropertyAutoExpandSelf` |

