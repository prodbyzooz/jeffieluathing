> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TextureGroup_t"
navbar: dynamic
asidebar: hide
---
# TextureGroup\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `3096 (0x0C18)`
- Size bytes: `3096`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Enabled" |
| `m_bReplaceTextureWithGradient` | [boolean](/cs2/api_reference/lua/base#boolean) | 1 (0x01) | - | - | `MPropertyFriendlyName`: "Author Texture As Gradient"<br />`MPropertySuppressExpr`: "( m\_nTextureType == SPRITECARD\_TEXTURE\_NORMALMAP \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ANIMMOTIONVEC \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_XYZ\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_NEGXYZ\_E \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_B \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_C \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ILLUMINATION\_GRADIENT \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_DEPTH )" |
| `m_hTexture` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Texture"<br />`MPropertySuppressExpr`: "m\_bReplaceTextureWithGradient"<br />`MPropertyAttributeEditor`: "AssetBrowse( vtex, \*showassetpreview )" |
| `m_Gradient` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Gradient"<br />`MPropertySuppressExpr`: "!m\_bReplaceTextureWithGradient" |
| `m_nTextureType` | [SpriteCardTextureType\_t](/cs2/dumped_data/schema/particles/SpriteCardTextureType_t) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Texture Type" |
| `m_nTextureChannels` | [SpriteCardTextureChannel\_t](/cs2/dumped_data/schema/particles/SpriteCardTextureChannel_t) | 44 (0x2C) | - | - | `MPropertyFriendlyName`: "Channel Mix"<br />`MPropertySuppressExpr`: "( m\_nTextureType == SPRITECARD\_TEXTURE\_NORMALMAP \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ANIMMOTIONVEC \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_XYZ\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_NEGXYZ\_E \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_B \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_C \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ILLUMINATION\_GRADIENT \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_DEPTH )" |
| `m_nTextureBlendMode` | [ParticleTextureLayerBlendType\_t](/cs2/dumped_data/schema/particles/ParticleTextureLayerBlendType_t) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Mix Blend Mode"<br />`MPropertySuppressExpr`: "( m\_nTextureType == SPRITECARD\_TEXTURE\_NORMALMAP \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ANIMMOTIONVEC \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_XYZ\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_NEGXYZ\_E \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_B \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_C \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ILLUMINATION\_GRADIENT \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_DEPTH )" |
| `m_TextureControls` | [TextureControls\_t](/cs2/dumped_data/schema/particles/TextureControls_t) | 432 (0x01B0) | - | - | `MPropertyFriendlyName`: "Texture Controls"<br />`MPropertySuppressExpr`: "( m\_nTextureType == SPRITECARD\_TEXTURE\_NORMALMAP \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ANIMMOTIONVEC \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_XYZ\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_6POINT\_NEGXYZ\_E \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_A \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_B \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_SPHERICAL\_HARMONICS\_C \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_ILLUMINATION\_GRADIENT \|\| m\_nTextureType == SPRITECARD\_TEXTURE\_DEPTH )" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_vecTexturesInput` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [TextureGroup\_t](/deadlock/dumped_data/schema/particles/TextureGroup_t) | class | differs |

