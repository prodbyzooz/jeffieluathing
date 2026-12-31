> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "inv_image_light_barn_t"
navbar: dynamic
asidebar: hide
---
# inv\_image\_light\_barn\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `color` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Color"<br />`MPropertyAttributeEditor`: "VectorColor()"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}" |
| `angle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Angle"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}" |
| `brightness` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Brightness"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 10" |
| `orbit_distance` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Orbit Distance"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 1000" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [inv\_image\_data\_t](/cs2/dumped_data/schema/client/inv_image_data_t) | `light0` | client | - |
| [inv\_image\_data\_t](/cs2/dumped_data/schema/client/inv_image_data_t) | `light1` | client | - |

