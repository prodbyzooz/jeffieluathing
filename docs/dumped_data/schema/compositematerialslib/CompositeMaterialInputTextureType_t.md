> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialInputTextureType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CompositeMaterialInputTextureType\_t

Schema enum in module `compositematerialslib`.

## Summary

- Kind: `enum`
- Module: `compositematerialslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `INPUT_TEXTURE_TYPE_DEFAULT` | `0` | `0x00` | `MPropertyFriendlyName`: "Default" |
| `INPUT_TEXTURE_TYPE_NORMALMAP` | `1` | `0x01` | `MPropertyFriendlyName`: "Normal Map" |
| `INPUT_TEXTURE_TYPE_COLOR` | `2` | `0x02` | `MPropertyFriendlyName`: "Color" |
| `INPUT_TEXTURE_TYPE_MASKS` | `3` | `0x03` | `MPropertyFriendlyName`: "Masks" |
| `INPUT_TEXTURE_TYPE_ROUGHNESS` | `4` | `0x04` | `MPropertyFriendlyName`: "Roughness" |
| `INPUT_TEXTURE_TYPE_PEARLESCENCE_MASK` | `5` | `0x05` | `MPropertyFriendlyName`: "Pearlescence Mask" |
| `INPUT_TEXTURE_TYPE_AO` | `6` | `0x06` | `MPropertyFriendlyName`: "Ambient Occlusion" |
| `INPUT_TEXTURE_TYPE_POSITION` | `7` | `0x07` | `MPropertyFriendlyName`: "Position" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialInputLooseVariable\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialInputLooseVariable_t) | `m_nTextureType` | compositematerialslib | - |

