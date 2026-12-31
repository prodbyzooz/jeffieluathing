> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_ControlpointLight"
navbar: dynamic
asidebar: hide
---
# C\_OP\_ControlpointLight

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `1776 (0x06F0)`
- Size bytes: `1776`
- Parent: `CParticleFunctionOperator`
- Inherited fields: `16`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionOperator](/cs2/dumped_data/schema/particles/CParticleFunctionOperator) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "initial color bias" |
| `m_nControlPoint1` | [number](/cs2/api_reference/lua/base#number) | 1648 (0x0670) | - | - | `MPropertyFriendlyName`: "light 1 control point" |
| `m_nControlPoint2` | [number](/cs2/api_reference/lua/base#number) | 1652 (0x0674) | - | - | `MPropertyFriendlyName`: "light 2 control point" |
| `m_nControlPoint3` | [number](/cs2/api_reference/lua/base#number) | 1656 (0x0678) | - | - | `MPropertyFriendlyName`: "light 3 control point" |
| `m_nControlPoint4` | [number](/cs2/api_reference/lua/base#number) | 1660 (0x067C) | - | - | `MPropertyFriendlyName`: "light 4 control point" |
| `m_vecCPOffset1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1664 (0x0680) | - | - | `MPropertyFriendlyName`: "light 1 control point offset" |
| `m_vecCPOffset2` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1676 (0x068C) | - | - | `MPropertyFriendlyName`: "light 2 control point offset" |
| `m_vecCPOffset3` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1688 (0x0698) | - | - | `MPropertyFriendlyName`: "light 3 control point offset" |
| `m_vecCPOffset4` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1700 (0x06A4) | - | - | `MPropertyFriendlyName`: "light 4 control point offset" |
| `m_LightFiftyDist1` | [number](/cs2/api_reference/lua/base#number) | 1712 (0x06B0) | - | - | `MPropertyFriendlyName`: "light 1 50% distance" |
| `m_LightZeroDist1` | [number](/cs2/api_reference/lua/base#number) | 1716 (0x06B4) | - | - | `MPropertyFriendlyName`: "light 1 0% distance" |
| `m_LightFiftyDist2` | [number](/cs2/api_reference/lua/base#number) | 1720 (0x06B8) | - | - | `MPropertyFriendlyName`: "light 2 50% distance" |
| `m_LightZeroDist2` | [number](/cs2/api_reference/lua/base#number) | 1724 (0x06BC) | - | - | `MPropertyFriendlyName`: "light 2 0% distance" |
| `m_LightFiftyDist3` | [number](/cs2/api_reference/lua/base#number) | 1728 (0x06C0) | - | - | `MPropertyFriendlyName`: "light 3 50% distance" |
| `m_LightZeroDist3` | [number](/cs2/api_reference/lua/base#number) | 1732 (0x06C4) | - | - | `MPropertyFriendlyName`: "light 3 0% distance" |
| `m_LightFiftyDist4` | [number](/cs2/api_reference/lua/base#number) | 1736 (0x06C8) | - | - | `MPropertyFriendlyName`: "light 4 50% distance" |
| `m_LightZeroDist4` | [number](/cs2/api_reference/lua/base#number) | 1740 (0x06CC) | - | - | `MPropertyFriendlyName`: "light 4 0% distance" |
| `m_LightColor1` | [Color](/cs2/api_reference/mathlib/color#color-1) | 1744 (0x06D0) | - | - | `MPropertyFriendlyName`: "light 1 color" |
| `m_LightColor2` | [Color](/cs2/api_reference/mathlib/color#color-1) | 1748 (0x06D4) | - | - | `MPropertyFriendlyName`: "light 2 color" |
| `m_LightColor3` | [Color](/cs2/api_reference/mathlib/color#color-1) | 1752 (0x06D8) | - | - | `MPropertyFriendlyName`: "light 3 color" |
| `m_LightColor4` | [Color](/cs2/api_reference/mathlib/color#color-1) | 1756 (0x06DC) | - | - | `MPropertyFriendlyName`: "light 4 color" |
| `m_bLightType1` | [boolean](/cs2/api_reference/lua/base#boolean) | 1760 (0x06E0) | - | - | `MPropertyFriendlyName`: "light 1 type 0=point 1=spot" |
| `m_bLightType2` | [boolean](/cs2/api_reference/lua/base#boolean) | 1761 (0x06E1) | - | - | `MPropertyFriendlyName`: "light 2 type 0=point 1=spot" |
| `m_bLightType3` | [boolean](/cs2/api_reference/lua/base#boolean) | 1762 (0x06E2) | - | - | `MPropertyFriendlyName`: "light 3 type 0=point 1=spot" |
| `m_bLightType4` | [boolean](/cs2/api_reference/lua/base#boolean) | 1763 (0x06E3) | - | - | `MPropertyFriendlyName`: "light 4 type 0=point 1=spot" |
| `m_bLightDynamic1` | [boolean](/cs2/api_reference/lua/base#boolean) | 1764 (0x06E4) | - | - | `MPropertyFriendlyName`: "light 1 dynamic light" |
| `m_bLightDynamic2` | [boolean](/cs2/api_reference/lua/base#boolean) | 1765 (0x06E5) | - | - | `MPropertyFriendlyName`: "light 2 dynamic light" |
| `m_bLightDynamic3` | [boolean](/cs2/api_reference/lua/base#boolean) | 1766 (0x06E6) | - | - | `MPropertyFriendlyName`: "light 3 dynamic light" |
| `m_bLightDynamic4` | [boolean](/cs2/api_reference/lua/base#boolean) | 1767 (0x06E7) | - | - | `MPropertyFriendlyName`: "light 4 dynamic light" |
| `m_bUseNormal` | [boolean](/cs2/api_reference/lua/base#boolean) | 1768 (0x06E8) | - | - | `MPropertyFriendlyName`: "compute normals from control points" |
| `m_bUseHLambert` | [boolean](/cs2/api_reference/lua/base#boolean) | 1769 (0x06E9) | - | - | `MPropertyFriendlyName`: "half-lambert normals" |
| `m_bClampLowerRange` | [boolean](/cs2/api_reference/lua/base#boolean) | 1774 (0x06EE) | - | - | `MPropertyFriendlyName`: "clamp minimum light value to initial color" |
| `m_bClampUpperRange` | [boolean](/cs2/api_reference/lua/base#boolean) | 1775 (0x06EF) | - | - | `MPropertyFriendlyName`: "clamp maximum light value to initial color" |

## Inherited Fields From CParticleFunction

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nOpEndCapState` | [ParticleEndcapMode\_t](/cs2/dumped_data/schema/particles/ParticleEndcapMode_t) | 384 (0x0180) | - | - | `MPropertyFriendlyName`: "operator end cap state"<br />`MPropertySortPriority`: -100 |
| `m_nToolsState` | [ParticleToolsState\_t](/cs2/dumped_data/schema/particles/ParticleToolsState_t) | 388 (0x0184) | - | - | `MPropertyFriendlyName`: "operator enabled in tools or game only"<br />`MPropertySortPriority`: -100 |
| `m_flOpStartFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 392 (0x0188) | - | - | `MPropertyStartGroup`: "Operator Fade"<br />`MPropertyFriendlyName`: "operator start fadein"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpEndFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 396 (0x018C) | - | - | `MPropertyFriendlyName`: "operator end fadein"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpStartFadeOutTime` | [number](/cs2/api_reference/lua/base#number) | 400 (0x0190) | - | - | `MPropertyFriendlyName`: "operator start fadeout"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpEndFadeOutTime` | [number](/cs2/api_reference/lua/base#number) | 404 (0x0194) | - | - | `MPropertyFriendlyName`: "operator end fadeout"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpFadeOscillatePeriod` | [number](/cs2/api_reference/lua/base#number) | 408 (0x0198) | - | - | `MPropertyFriendlyName`: "operator fade oscillate"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_bNormalizeToStopTime` | [boolean](/cs2/api_reference/lua/base#boolean) | 412 (0x019C) | - | - | `MPropertyFriendlyName`: "normalize fade times to endcap"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeOffsetMin` | [number](/cs2/api_reference/lua/base#number) | 416 (0x01A0) | - | - | `MPropertyStartGroup`: "Operator Fade Time Offset"<br />`MPropertyFriendlyName`: "operator fade time offset min"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeOffsetMax` | [number](/cs2/api_reference/lua/base#number) | 420 (0x01A4) | - | - | `MPropertyFriendlyName`: "operator fade time offset max"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_nOpTimeOffsetSeed` | [number](/cs2/api_reference/lua/base#number) | 424 (0x01A8) | - | - | `MPropertyFriendlyName`: "operator fade time offset seed"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_nOpTimeScaleSeed` | [number](/cs2/api_reference/lua/base#number) | 428 (0x01AC) | - | - | `MPropertyStartGroup`: "Operator Fade Timescale Modifiers"<br />`MPropertyFriendlyName`: "operator fade time scale seed"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeScaleMin` | [number](/cs2/api_reference/lua/base#number) | 432 (0x01B0) | - | - | `MPropertyFriendlyName`: "operator fade time scale min"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeScaleMax` | [number](/cs2/api_reference/lua/base#number) | 436 (0x01B4) | - | - | `MPropertyFriendlyName`: "operator fade time scale max"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_bDisableOperator` | [boolean](/cs2/api_reference/lua/base#boolean) | 442 (0x01BA) | - | - | `MPropertyStartGroup`<br />`MPropertySuppressField` |
| `m_Notes` | [string](/cs2/api_reference/lua/base#string) | 448 (0x01C0) | - | - | `MPropertyFriendlyName`: "operator help and notes"<br />`MParticleHelpField`<br />`MPropertyAttributeEditor`: "TextBlock()"<br />`MPropertySortPriority`: -100 |

## Inherited Fields From CParticleFunctionOperator

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_ControlpointLight](/deadlock/dumped_data/schema/particles/C_OP_ControlpointLight) | class | differs |

