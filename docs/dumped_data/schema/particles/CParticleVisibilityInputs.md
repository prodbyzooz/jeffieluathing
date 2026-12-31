> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleVisibilityInputs"
navbar: dynamic
asidebar: hide
---
# CParticleVisibilityInputs

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flCameraBias` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "camera depth bias" |
| `m_nCPin` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "input control point number" |
| `m_flProxyRadius` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "input proxy radius"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flInputMin` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "input proxy pixel visibility minimum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flInputMax` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "input proxy pixel visibility maximum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flInputPixelVisFade` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "input proxy pixel visibility fade out time"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flNoPixelVisibilityFallback` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "input proxy unsupported hardware fallback value"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flDistanceInputMin` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "input distance minimum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flDistanceInputMax` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "input distance maximum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flDotInputMin` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | `MPropertyFriendlyName`: "input dot minimum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flDotInputMax` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "input dot maximum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_bDotCPAngles` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | `MPropertyFriendlyName`: "input dot use CP angles"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_bDotCameraAngles` | [boolean](/cs2/api_reference/lua/base#boolean) | 45 (0x2D) | - | - | `MPropertyFriendlyName`: "input dot use Camera angles"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flAlphaScaleMin` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "output alpha scale minimum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flAlphaScaleMax` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | `MPropertyFriendlyName`: "output alpha scale maximum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flRadiusScaleMin` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | `MPropertyFriendlyName`: "output radius scale minimum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flRadiusScaleMax` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MPropertyFriendlyName`: "output radius scale maximum"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_flRadiusScaleFOVBase` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | `MPropertyFriendlyName`: "output radius FOV scale base"<br />`MPropertySuppressExpr`: "m\_nCPin == -1" |
| `m_bRightEye` | [boolean](/cs2/api_reference/lua/base#boolean) | 68 (0x44) | - | - | `MPropertyFriendlyName`: "vr camera right eye"<br />`MParticleAdvancedField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFunctionRenderer](/cs2/dumped_data/schema/particles/CParticleFunctionRenderer) | `VisibilityInputs` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleVisibilityInputs](/deadlock/dumped_data/schema/particles/CParticleVisibilityInputs) | class | differs |

