> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RenderProjected"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RenderProjected

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `3928 (0x0F58)`
- Size bytes: `3928`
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
| `m_bProjectCharacter` | [boolean](/cs2/api_reference/lua/base#boolean) | 560 (0x0230) | - | - | `MPropertyFriendlyName`: "project on characters"<br />`MPropertySuppressExpr`: "mod != dota" |
| `m_bProjectWorld` | [boolean](/cs2/api_reference/lua/base#boolean) | 561 (0x0231) | - | - | `MPropertyFriendlyName`: "project on world"<br />`MPropertySuppressExpr`: "mod != dota" |
| `m_bProjectWater` | [boolean](/cs2/api_reference/lua/base#boolean) | 562 (0x0232) | - | - | `MPropertyFriendlyName`: "project on water"<br />`MPropertySuppressExpr`: "mod != dota" |
| `m_bFlipHorizontal` | [boolean](/cs2/api_reference/lua/base#boolean) | 563 (0x0233) | - | - | `MPropertyFriendlyName`: "flip horizontal" |
| `m_bEnableProjectedDepthControls` | [boolean](/cs2/api_reference/lua/base#boolean) | 564 (0x0234) | - | - | `MPropertyFriendlyName`: "enable projected depth controls" |
| `m_flMinProjectionDepth` | [number](/cs2/api_reference/lua/base#number) | 568 (0x0238) | - | - | `MPropertyFriendlyName`: "min projection depth"<br />`MPropertySuppressExpr`: "!m\_bEnableProjectedDepthControls" |
| `m_flMaxProjectionDepth` | [number](/cs2/api_reference/lua/base#number) | 572 (0x023C) | - | - | `MPropertyFriendlyName`: "max projection depth"<br />`MPropertySuppressExpr`: "!m\_bEnableProjectedDepthControls" |
| `m_vecProjectedMaterials` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RenderProjectedMaterial\_t](/cs2/dumped_data/schema/particles/RenderProjectedMaterial_t)&gt; | 576 (0x0240) | - | - | `MPropertyFriendlyName`: "materials"<br />`MParticleRequireDefaultArrayEntry`<br />`MPropertyAutoExpandSelf` |
| `m_flAnimationTimeScale` | [number](/cs2/api_reference/lua/base#number) | 976 (0x03D0) | - | - | `MPropertyFriendlyName`: "sheet animation time scale" |
| `m_bOrientToNormal` | [boolean](/cs2/api_reference/lua/base#boolean) | 980 (0x03D4) | - | - | `MPropertyFriendlyName`: "orient to normal" |
| `m_MaterialVars` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialVariable\_t](/cs2/dumped_data/schema/particles/MaterialVariable_t)&gt; | 984 (0x03D8) | - | - | `MPropertyFriendlyName`: "material variables"<br />`MPropertyAutoExpandSelf` |
| `m_nAlpha2Field` | [number](/cs2/api_reference/lua/base#number) | 2136 (0x0858) | - | - | `MPropertyFriendlyName`: "per-particle alpha scale attribute"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySortPriority`: 700 |
| `m_nColorBlendType` | [ParticleColorBlendType\_t](/cs2/dumped_data/schema/particleslib/ParticleColorBlendType_t) | 3896 (0x0F38) | - | - | `MPropertyFriendlyName`: "color blend type"<br />`MPropertySortPriority`: 700 |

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
| Deadlock | particles | [C\_OP\_RenderProjected](/deadlock/dumped_data/schema/particles/C_OP_RenderProjected) | class | differs |

