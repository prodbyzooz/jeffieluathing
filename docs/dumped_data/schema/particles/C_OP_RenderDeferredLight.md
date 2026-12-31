> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RenderDeferredLight"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RenderDeferredLight

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `2376 (0x0948)`
- Size bytes: `2376`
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
| `m_flRadiusScale` | [number](/cs2/api_reference/lua/base#number) | 560 (0x0230) | - | - | `MPropertyStartGroup`: "+Renderer Modifiers"<br />`MPropertyFriendlyName`: "radius scale"<br />`MPropertySortPriority`: 700 |
| `m_flAlphaScale` | [number](/cs2/api_reference/lua/base#number) | 564 (0x0234) | - | - | `MPropertyFriendlyName`: "alpha scale"<br />`MPropertySortPriority`: 700 |
| `m_nAlpha2Field` | [number](/cs2/api_reference/lua/base#number) | 568 (0x0238) | - | - | `MPropertyFriendlyName`: "per-particle alpha scale attribute"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySortPriority`: 700 |
| `m_nColorBlendType` | [ParticleColorBlendType\_t](/cs2/dumped_data/schema/particleslib/ParticleColorBlendType_t) | 2328 (0x0918) | - | - | `MPropertyFriendlyName`: "color blend type"<br />`MPropertySortPriority`: 700 |
| `m_bUseTexture` | [boolean](/cs2/api_reference/lua/base#boolean) | 2332 (0x091C) | - | - | `MPropertyStartGroup`: "+Projected Texture Light"<br />`MPropertyFriendlyName`: "use texture for light" |
| `m_bUseAlphaTestWindow` | [boolean](/cs2/api_reference/lua/base#boolean) | 2333 (0x091D) | - | - | `MPropertyFriendlyName`: "use alpha test window"<br />`MPropertySuppressExpr`: "!m\_bUseTexture" |
| `m_hTexture` | [value.View](/cs2/api_reference/engine/value#valueview) | 2336 (0x0920) | - | - | `MPropertyFriendlyName`: "texture"<br />`MPropertySuppressExpr`: "!m\_bUseTexture" |
| `m_nAlphaTestPointField` | [number](/cs2/api_reference/lua/base#number) | 2344 (0x0928) | - | - | `MPropertyFriendlyName`: "alpha test point scale field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySuppressExpr`: "!m\_bUseTexture" |
| `m_nAlphaTestRangeField` | [number](/cs2/api_reference/lua/base#number) | 2348 (0x092C) | - | - | `MPropertyFriendlyName`: "alpha test range scale field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySuppressExpr`: "!m\_bUseTexture" |
| `m_nAlphaTestSharpnessField` | [number](/cs2/api_reference/lua/base#number) | 2352 (0x0930) | - | - | `MPropertyFriendlyName`: "alpha test sharpness scale field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySuppressExpr`: "!m\_bUseTexture" |
| `m_flLightDistance` | [number](/cs2/api_reference/lua/base#number) | 2356 (0x0934) | - | - | `MPropertyStartGroup`<br />`MPropertyFriendlyName`: "spotlight distance" |
| `m_flStartFalloff` | [number](/cs2/api_reference/lua/base#number) | 2360 (0x0938) | - | - | `MPropertyFriendlyName`: "light start falloff" |
| `m_flDistanceFalloff` | [number](/cs2/api_reference/lua/base#number) | 2364 (0x093C) | - | - | `MPropertyFriendlyName`: "spotlight distance falloff" |
| `m_flSpotFoV` | [number](/cs2/api_reference/lua/base#number) | 2368 (0x0940) | - | - | `MPropertyFriendlyName`: "spotlight FoV" |
| `m_nHSVShiftControlPoint` | [number](/cs2/api_reference/lua/base#number) | 2372 (0x0944) | - | - | `MPropertyFriendlyName`: "HSV Shift Control Point" |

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
| Deadlock | particles | [C\_OP\_RenderDeferredLight](/deadlock/dumped_data/schema/particles/C_OP_RenderDeferredLight) | class | differs |

