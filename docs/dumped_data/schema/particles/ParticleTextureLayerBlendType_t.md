> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleTextureLayerBlendType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleTextureLayerBlendType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SPRITECARD_TEXTURE_BLEND_MULTIPLY` | `0` | `0x00` | `MPropertyFriendlyName`: "Multiply" |
| `SPRITECARD_TEXTURE_BLEND_MOD2X` | `1` | `0x01` | `MPropertyFriendlyName`: "Mod2X" |
| `SPRITECARD_TEXTURE_BLEND_REPLACE` | `2` | `0x02` | `MPropertyFriendlyName`: "Replace" |
| `SPRITECARD_TEXTURE_BLEND_ADD` | `3` | `0x03` | `MPropertyFriendlyName`: "Add" |
| `SPRITECARD_TEXTURE_BLEND_SUBTRACT` | `4` | `0x04` | `MPropertyFriendlyName`: "Subtract" |
| `SPRITECARD_TEXTURE_BLEND_AVERAGE` | `5` | `0x05` | `MPropertyFriendlyName`: "Average" |
| `SPRITECARD_TEXTURE_BLEND_LUMINANCE` | `6` | `0x06` | `MPropertyFriendlyName`: "Luminance" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [TextureGroup\_t](/cs2/dumped_data/schema/particles/TextureGroup_t) | `m_nTextureBlendMode` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleTextureLayerBlendType\_t](/deadlock/dumped_data/schema/particles/ParticleTextureLayerBlendType_t) | enum | identical |

