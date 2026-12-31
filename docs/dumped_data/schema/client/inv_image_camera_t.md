> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "inv_image_camera_t"
navbar: dynamic
asidebar: hide
---
# inv\_image\_camera\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `angle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Angle"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}" |
| `fov_h` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Horizontal FOV"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 360" |
| `fov_v` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Vertical FOV"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 360" |
| `znear` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Z Near"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 1000" |
| `zfar` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Z Far"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 1000" |
| `target` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Target"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}" |
| `target_nudge` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Target Nudge"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}" |
| `orbit_distance` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | `MPropertyFriendlyName`: "Orbit Distance"<br />`MCustomFGDMetadata`: "\{ reset\_to\_default\_icon = true \}"<br />`MPropertyAttributeRange`: "0 1000" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [inv\_image\_data\_t](/cs2/dumped_data/schema/client/inv_image_data_t) | `camera` | client | - |

