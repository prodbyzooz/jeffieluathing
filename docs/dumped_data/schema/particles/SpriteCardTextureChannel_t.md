> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SpriteCardTextureChannel_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SpriteCardTextureChannel\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 14

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGB` | `0` | `0x00` | `MPropertyFriendlyName`: "RGB" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGBA` | `1` | `0x01` | `MPropertyFriendlyName`: "RGBA" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_A` | `2` | `0x02` | `MPropertyFriendlyName`: "Alpha" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGB_A` | `3` | `0x03` | `MPropertyFriendlyName`: "RGB with Alpha Passthrough" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGB_ALPHAMASK` | `4` | `0x04` | `MPropertyFriendlyName`: "RGB with Alpha Mask" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGB_RGBMASK` | `5` | `0x05` | `MPropertyFriendlyName`: "RGB with RGB as Alpha Mask" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGBA_RGBALPHA` | `6` | `0x06` | `MPropertyFriendlyName`: "RGBA with RGB as Alpha" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_A_RGBALPHA` | `7` | `0x07` | `MPropertyFriendlyName`: "Alpha with RGB as Alpha" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RGB_A_RGBALPHA` | `8` | `0x08` | `MPropertyFriendlyName`: "RGB with RGB as Alpha Passthrough" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_R` | `9` | `0x09` | `MPropertyFriendlyName`: "Red Channel" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_G` | `10` | `0x0A` | `MPropertyFriendlyName`: "Green Channel" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_B` | `11` | `0x0B` | `MPropertyFriendlyName`: "Blue Channel" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_RALPHA` | `12` | `0x0C` | `MPropertyFriendlyName`: "Red with Red as Alpha" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_GALPHA` | `13` | `0x0D` | `MPropertyFriendlyName`: "Green with Green as Alpha" |
| `SPRITECARD_TEXTURE_CHANNEL_MIX_BALPHA` | `14` | `0x0E` | `MPropertyFriendlyName`: "Blue with Blue as Alpha" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [TextureGroup\_t](/cs2/dumped_data/schema/particles/TextureGroup_t) | `m_nTextureChannels` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [SpriteCardTextureChannel\_t](/deadlock/dumped_data/schema/particles/SpriteCardTextureChannel_t) | enum | identical |

