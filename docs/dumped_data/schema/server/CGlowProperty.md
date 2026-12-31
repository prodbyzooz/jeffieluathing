> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGlowProperty"
navbar: dynamic
asidebar: hide
---
# CGlowProperty

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fGlowColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | `MNotSaved` |
| `m_iGlowType` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_iGlowTeam` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | `MNotSaved` |
| `m_nGlowRange` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | `MNotSaved` |
| `m_nGlowRangeMin` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MNotSaved` |
| `m_glowColorOverride` | [Color](/cs2/api_reference/mathlib/color#color-1) | 64 (0x40) | - | - | `MNotSaved` |
| `m_bFlashing` | [boolean](/cs2/api_reference/lua/base#boolean) | 68 (0x44) | - | - | `MNotSaved` |
| `m_flGlowTime` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | `MNotSaved` |
| `m_flGlowStartTime` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | `MNotSaved` |
| `m_bEligibleForScreenHighlight` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | - |
| `m_bGlowing` | [boolean](/cs2/api_reference/lua/base#boolean) | 81 (0x51) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_Glow` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CGlowProperty](/cs2/dumped_data/schema/client/CGlowProperty) | class | - |
| Deadlock | server | [CGlowProperty](/deadlock/dumped_data/schema/server/CGlowProperty) | class | differs |

