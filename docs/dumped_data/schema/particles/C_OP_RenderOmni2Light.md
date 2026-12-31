> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RenderOmni2Light"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RenderOmni2Light

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `11912 (0x2E88)`
- Size bytes: `11912`
- Parent: `CParticleFunctionRenderer`
- Inherited fields: `18`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionRenderer](/cs2/dumped_data/schema/particles/CParticleFunctionRenderer) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLightType` | [ParticleOmni2LightTypeChoiceList\_t](/cs2/dumped_data/schema/particles/ParticleOmni2LightTypeChoiceList_t) | 560 (0x0230) | - | - | `MPropertyFriendlyName`: "Type" |
| `m_nMaxAllowed` | [number](/cs2/api_reference/lua/base#number) | 564 (0x0234) | - | - | `MPropertyFriendlyName`: "maximum light count"<br />`MPropertyAttributeRange`: "1 512" |
| `m_nColorBlendType` | [ParticleColorBlendType\_t](/cs2/dumped_data/schema/particleslib/ParticleColorBlendType_t) | 2320 (0x0910) | - | - | `MPropertyFriendlyName`: "Color Blend Type"<br />`MPropertySortPriority`: 700 |
| `m_strLightStyle` | [string](/cs2/api_reference/lua/base#string) | 2328 (0x0918) | - | - | `MPropertyFriendlyName`: "light style"<br />`MPropertyAttributeEditor`: "VDataChoice( scripts/light\_styles.vdata )"<br />`MPropertySortPriority`: 700 |
| `m_nBrightnessUnit` | [ParticleLightUnitChoiceList\_t](/cs2/dumped_data/schema/particles/ParticleLightUnitChoiceList_t) | 2712 (0x0A98) | - | - | - |
| `m_bCastShadows` | [boolean](/cs2/api_reference/lua/base#boolean) | 3472 (0x0D90) | - | - | `MPropertyFriendlyName`: "Shadows"<br />`MPropertySuppressExpr`: "mod == csgo" |
| `m_bDynamicBounce` | [boolean](/cs2/api_reference/lua/base#boolean) | 3473 (0x0D91) | - | - | `MPropertyFriendlyName`: "Dynamic Bounce (RTGI)"<br />`MPropertySuppressExpr`: "!m\_bCastShadows \|\| mod == csgo" |
| `m_bFog` | [boolean](/cs2/api_reference/lua/base#boolean) | 3856 (0x0F10) | - | - | `MPropertyFriendlyName`: "Fog" |
| `m_nOrientationType` | [ParticleOmni2LighOrientationChoiceList\_t](/cs2/dumped_data/schema/particles/ParticleOmni2LighOrientationChoiceList_t) | 4616 (0x1208) | - | - | `MPropertyFriendlyName`: "Light Orientation Type" |
| `m_hLightCookie` | [value.View](/cs2/api_reference/engine/value#valueview) | 11888 (0x2E70) | - | - | `MPropertyFriendlyName`: "Cookie" |
| `m_bSphericalCookie` | [boolean](/cs2/api_reference/lua/base#boolean) | 11896 (0x2E78) | - | - | `MPropertyFriendlyName`: "Cookie is Spherically Mapped"<br />`MPropertySuppressExpr`: "m\_nLightType == PARTICLE\_OMNI2\_LIGHT\_TYPE\_BARN" |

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

## Inherited Fields From CParticleFunctionRenderer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `VisibilityInputs` | [CParticleVisibilityInputs](/cs2/dumped_data/schema/particles/CParticleVisibilityInputs) | 480 (0x01E0) | - | - | `MPropertySortPriority`: -1 |
| `m_bCannotBeRefracted` | [boolean](/cs2/api_reference/lua/base#boolean) | 552 (0x0228) | - | - | `MPropertyStartGroup`: "Rendering filter"<br />`MPropertyFriendlyName`: "I cannot be refracted through refracting objects like water"<br />`MPropertySortPriority`: -1 |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_RenderOmni2Light](/deadlock/dumped_data/schema/particles/C_OP_RenderOmni2Light) | class | differs |

