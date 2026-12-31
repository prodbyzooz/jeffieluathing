> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFlashlightEffect"
navbar: dynamic
asidebar: hide
---
# CFlashlightEffect

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `736 (0x02E0)`
- Size bytes: `736`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsOn` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_bMuzzleFlashEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |
| `m_flMuzzleFlashBrightness` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_quatMuzzleFlashOrientation` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 48 (0x30) | - | - | - |
| `m_vecMuzzleFlashOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 64 (0x40) | - | - | - |
| `m_flFov` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_flFarZ` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flLinearAtten` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_bCastsShadows` | [boolean](/cs2/api_reference/lua/base#boolean) | 88 (0x58) | - | - | - |
| `m_flCurrentPullBackDist` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_FlashlightTexture` | [value.View](/cs2/api_reference/engine/value#valueview) | 96 (0x60) | - | - | - |
| `m_MuzzleFlashTexture` | [value.View](/cs2/api_reference/engine/value#valueview) | 104 (0x68) | - | - | - |
| `m_textureName` | [string](/cs2/api_reference/lua/base#string) | 112 (0x70) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | client | [CFlashlightEffect](/deadlock/dumped_data/schema/client/CFlashlightEffect) | class | differs |

