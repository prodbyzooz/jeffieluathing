> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "inv_image_data_t"
navbar: dynamic
asidebar: hide
---
# inv\_image\_data\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `240 (0xF0)`
- Size bytes: `240`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `map` | [inv\_image\_map\_t](/cs2/dumped_data/schema/client/inv_image_map_t) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Map"<br />`MPropertyAutoExpandSelf` |
| `item` | [inv\_image\_item\_t](/cs2/dumped_data/schema/client/inv_image_item_t) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Item"<br />`MPropertyAutoExpandSelf` |
| `camera` | [inv\_image\_camera\_t](/cs2/dumped_data/schema/client/inv_image_camera_t) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Camera"<br />`MPropertyAutoExpandSelf` |
| `lightsun` | [inv\_image\_light\_sun\_t](/cs2/dumped_data/schema/client/inv_image_light_sun_t) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "Sun light"<br />`MPropertyDescription`: "Shadowed."<br />`MPropertyAutoExpandSelf` |
| `lightfill` | [inv\_image\_light\_fill\_t](/cs2/dumped_data/schema/client/inv_image_light_fill_t) | 132 (0x84) | - | - | `MPropertyFriendlyName`: "Fill light"<br />`MPropertyDescription`: "No Shadows."<br />`MPropertyAutoExpandSelf` |
| `light0` | [inv\_image\_light\_barn\_t](/cs2/dumped_data/schema/client/inv_image_light_barn_t) | 160 (0xA0) | - | - | `MPropertyFriendlyName`: "Barn light 0"<br />`MPropertyDescription`: "Shadowed."<br />`MPropertyAutoExpandSelf` |
| `light1` | [inv\_image\_light\_barn\_t](/cs2/dumped_data/schema/client/inv_image_light_barn_t) | 192 (0xC0) | - | - | `MPropertyFriendlyName`: "Barn light 1"<br />`MPropertyDescription`: "Shadowed."<br />`MPropertyAutoExpandSelf` |
| `clearcolor` | [inv\_image\_clearcolor\_t](/cs2/dumped_data/schema/client/inv_image_clearcolor_t) | 224 (0xE0) | - | - | `MPropertyFriendlyName`: "Clear Color"<br />`MPropertyDescription`<br />`MPropertyAutoExpandSelf` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CInventoryImageData](/cs2/dumped_data/schema/client/CInventoryImageData) | `inventory_image_data` | client | - |

