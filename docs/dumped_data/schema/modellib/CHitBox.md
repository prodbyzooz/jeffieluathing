> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CHitBox"
navbar: dynamic
asidebar: hide
---
# CHitBox

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_sSurfaceProperty` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_sBoneName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_vMinBounds` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `m_vMaxBounds` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |
| `m_flShapeRadius` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nBoneNameHash` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nGroupId` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nShapeType` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_bTranslationOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 61 (0x3D) | - | - | - |
| `m_CRC` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_cRenderColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 68 (0x44) | - | - | - |
| `m_nHitBoxIndex` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CHitBoxSet](/cs2/dumped_data/schema/modellib/CHitBoxSet) | `m_HitBoxes` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CHitBox](/deadlock/dumped_data/schema/modellib/CHitBox) | class | differs |

