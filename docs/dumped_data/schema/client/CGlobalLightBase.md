> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGlobalLightBase"
navbar: dynamic
asidebar: hide
---
# CGlobalLightBase

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1216 (0x04C0)`
- Size bytes: `1216`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bSpotLight` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_SpotLightOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_SpotLightAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 32 (0x20) | - | - | - |
| `m_ShadowDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |
| `m_AmbientDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 56 (0x38) | - | - | - |
| `m_SpecularDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 68 (0x44) | - | - | - |
| `m_InspectorSpecularDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 80 (0x50) | - | - | - |
| `m_flSpecularPower` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_flSpecularIndependence` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_SpecularColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 100 (0x64) | - | - | - |
| `m_bStartDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 104 (0x68) | - | - | - |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 105 (0x69) | - | - | - |
| `m_LightColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 108 (0x6C) | - | - | - |
| `m_AmbientColor1` | [Color](/cs2/api_reference/mathlib/color#color-1) | 112 (0x70) | - | - | - |
| `m_AmbientColor2` | [Color](/cs2/api_reference/mathlib/color#color-1) | 116 (0x74) | - | - | - |
| `m_AmbientColor3` | [Color](/cs2/api_reference/mathlib/color#color-1) | 120 (0x78) | - | - | - |
| `m_flSunDistance` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flFOV` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_flNearZ` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_flFarZ` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_bEnableShadows` | [boolean](/cs2/api_reference/lua/base#boolean) | 140 (0x8C) | - | - | - |
| `m_bOldEnableShadows` | [boolean](/cs2/api_reference/lua/base#boolean) | 141 (0x8D) | - | - | - |
| `m_bBackgroundClearNotRequired` | [boolean](/cs2/api_reference/lua/base#boolean) | 142 (0x8E) | - | - | - |
| `m_flCloudScale` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_flCloud1Speed` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_flCloud1Direction` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flCloud2Speed` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flCloud2Direction` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_flAmbientScale1` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_flAmbientScale2` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_flGroundScale` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_flLightScale` | [number](/cs2/api_reference/lua/base#number) | 188 (0xBC) | - | - | - |
| `m_flFoWDarkness` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_bEnableSeparateSkyboxFog` | [boolean](/cs2/api_reference/lua/base#boolean) | 196 (0xC4) | - | - | - |
| `m_vFowColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 200 (0xC8) | - | - | - |
| `m_ViewOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 212 (0xD4) | - | - | - |
| `m_ViewAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 224 (0xE0) | - | - | - |
| `m_flViewFoV` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | - |
| `m_WorldPoints` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 8&gt; | 240 (0xF0) | - | - | - |
| `m_vFogOffsetLayer0` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 1192 (0x04A8) | - | - | - |
| `m_vFogOffsetLayer1` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 1200 (0x04B0) | - | - | - |
| `m_hEnvWind` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 1208 (0x04B8) | - | - | - |
| `m_hEnvSky` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 1212 (0x04BC) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_GlobalLight](/cs2/dumped_data/schema/client/C_GlobalLight) | - | client | class |

