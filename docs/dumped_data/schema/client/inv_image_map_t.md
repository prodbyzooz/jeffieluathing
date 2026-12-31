> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "inv_image_map_t"
navbar: dynamic
asidebar: hide
---
# inv\_image\_map\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `map_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Map"<br />`MPropertyLeafChoiceProviderFn` |
| `map_rotation` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Rotation"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "-180 180" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [inv\_image\_data\_t](/cs2/dumped_data/schema/client/inv_image_data_t) | `map` | client | - |

