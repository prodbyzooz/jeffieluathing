> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_IronSightController"
navbar: dynamic
asidebar: hide
---
# C\_IronSightController

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIronSightAvailable` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_flIronSightAmount` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flIronSightAmountGained` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flIronSightAmountBiased` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flIronSightAmount_Interpolated` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flIronSightAmountGained_Interpolated` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flIronSightAmountBiased_Interpolated` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flInterpolationLastUpdated` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_angDeltaAverage` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[QAngle](/cs2/api_reference/mathlib/angle#qangle), 8&gt; | 48 (0x30) | - | - | - |
| `m_angViewLast` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 144 (0x90) | - | - | - |
| `m_vecDotCoords` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 156 (0x9C) | - | - | - |
| `m_flFiringInaccuracyExtraWidthMultiplier` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_flSpeedRatio` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSWeaponBase](/cs2/dumped_data/schema/client/C_CSWeaponBase) | `m_IronSightController` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CIronSightController](/cs2/dumped_data/schema/server/CIronSightController) | class | - |

