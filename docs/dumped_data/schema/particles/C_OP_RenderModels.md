> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RenderModels"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RenderModels

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `12008 (0x2EE8)`
- Size bytes: `12008`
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
| `m_bOnlyRenderInEffectsBloomPass` | [boolean](/cs2/api_reference/lua/base#boolean) | 560 (0x0230) | - | - | `MPropertyFriendlyName`: "Only Render in effects bloom pass"<br />`MPropertySortPriority`: 1100 |
| `m_bOnlyRenderInEffectsWaterPass` | [boolean](/cs2/api_reference/lua/base#boolean) | 561 (0x0231) | - | - | `MPropertyFriendlyName`: "Only Render in effects water pass"<br />`MPropertySortPriority`: 1050<br />`MPropertySuppressExpr`: "mod != csgo && mod != hlx" |
| `m_bUseMixedResolutionRendering` | [boolean](/cs2/api_reference/lua/base#boolean) | 562 (0x0232) | - | - | `MPropertyFriendlyName`: "Use Mixed Resolution Rendering"<br />`MPropertySortPriority`: 1200 |
| `m_bOnlyRenderInEffecsGameOverlay` | [boolean](/cs2/api_reference/lua/base#boolean) | 563 (0x0233) | - | - | `MPropertyFriendlyName`: "Only Render in effects game overlay pass"<br />`MPropertySortPriority`: 1210<br />`MPropertySuppressExpr`: "mod != csgo" |
| `m_ModelList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelReference\_t](/cs2/dumped_data/schema/particles/ModelReference_t)&gt; | 568 (0x0238) | - | - | `MPropertyFriendlyName`: "models"<br />`MParticleRequireDefaultArrayEntry`<br />`MPropertyAutoExpandSelf`<br />`MPropertySortPriority`: 775 |
| `m_nBodyGroupField` | [number](/cs2/api_reference/lua/base#number) | 592 (0x0250) | - | - | `MPropertyFriendlyName`: "bodygroup field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar" |
| `m_nSubModelField` | [number](/cs2/api_reference/lua/base#number) | 596 (0x0254) | - | - | `MPropertyFriendlyName`: "submodel field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar" |
| `m_bIgnoreNormal` | [boolean](/cs2/api_reference/lua/base#boolean) | 600 (0x0258) | - | - | `MPropertyStartGroup`: "Orientation"<br />`MPropertyFriendlyName`: "ignore normal"<br />`MPropertySortPriority`: 750 |
| `m_bOrientZ` | [boolean](/cs2/api_reference/lua/base#boolean) | 601 (0x0259) | - | - | `MPropertyFriendlyName`: "orient model z to normal"<br />`MPropertySortPriority`: 750<br />`MPropertySuppressExpr`: "m\_bIgnoreNormal" |
| `m_bCenterOffset` | [boolean](/cs2/api_reference/lua/base#boolean) | 602 (0x025A) | - | - | `MPropertyFriendlyName`: "center mesh"<br />`MPropertySortPriority`: 750 |
| `m_bIgnoreRadius` | [boolean](/cs2/api_reference/lua/base#boolean) | 4112 (0x1010) | - | - | `MPropertyStartGroup`: "Model Scale"<br />`MPropertyFriendlyName`: "ignore radius"<br />`MPropertySortPriority`: 700 |
| `m_nModelScaleCP` | [number](/cs2/api_reference/lua/base#number) | 4116 (0x1014) | - | - | `MPropertyFriendlyName`: "model scale CP"<br />`MPropertySortPriority`: 700 |
| `m_bLocalScale` | [boolean](/cs2/api_reference/lua/base#boolean) | 5872 (0x16F0) | - | - | `MPropertyFriendlyName`: "apply scales in local model space"<br />`MPropertySortPriority`: 700 |
| `m_nSizeCullBloat` | [number](/cs2/api_reference/lua/base#number) | 5876 (0x16F4) | - | - | `MPropertyFriendlyName`: "model size cull bloat"<br />`MPropertyAttributeChoiceName`: "particlefield\_size\_cull\_bloat" |
| `m_bAnimated` | [boolean](/cs2/api_reference/lua/base#boolean) | 5880 (0x16F8) | - | - | `MPropertyStartGroup`: "Animation"<br />`MPropertyFriendlyName`: "animated"<br />`MPropertySortPriority`: 500 |
| `m_bScaleAnimationRate` | [boolean](/cs2/api_reference/lua/base#boolean) | 6264 (0x1878) | - | - | `MPropertyFriendlyName`: "scale animation rate"<br />`MPropertySortPriority`: 500<br />`MPropertySuppressExpr`: "!m\_bAnimated" |
| `m_bForceLoopingAnimation` | [boolean](/cs2/api_reference/lua/base#boolean) | 6265 (0x1879) | - | - | `MPropertyFriendlyName`: "force looping animations"<br />`MPropertySortPriority`: 500<br />`MPropertySuppressExpr`: "!m\_bAnimated" |
| `m_bResetAnimOnStop` | [boolean](/cs2/api_reference/lua/base#boolean) | 6266 (0x187A) | - | - | `MPropertyFriendlyName`: "reset animation frame on stop"<br />`MPropertySortPriority`: 500<br />`MPropertySuppressExpr`: "!m\_bAnimated" |
| `m_bManualAnimFrame` | [boolean](/cs2/api_reference/lua/base#boolean) | 6267 (0x187B) | - | - | `MPropertyFriendlyName`: "set animation frame manually"<br />`MPropertySortPriority`: 500<br />`MPropertySuppressExpr`: "!m\_bAnimated" |
| `m_nAnimationScaleField` | [number](/cs2/api_reference/lua/base#number) | 6268 (0x187C) | - | - | `MPropertyFriendlyName`: "animation rate scale field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySortPriority`: 500<br />`MPropertySuppressExpr`: "!(m\_bAnimated && m\_bScaleAnimationRate)" |
| `m_nAnimationField` | [number](/cs2/api_reference/lua/base#number) | 6272 (0x1880) | - | - | `MPropertyStartGroup`: "Animation"<br />`MPropertyFriendlyName`: "animation sequence field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySortPriority`: 500 |
| `m_nManualFrameField` | [number](/cs2/api_reference/lua/base#number) | 6276 (0x1884) | - | - | `MPropertyFriendlyName`: "manual animation frame field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySortPriority`: 500<br />`MPropertySuppressExpr`: "!(m\_bAnimated && m\_bManualAnimFrame)" |
| `m_ActivityName` | [string](/cs2/api_reference/lua/base#string) | 6280 (0x1888) | - | - | `MPropertyFriendlyName`: "activity override"<br />`MPropertySuppressExpr`: "mod != dota"<br />`MPropertySortPriority`: 500 |
| `m_SequenceName` | [string](/cs2/api_reference/lua/base#string) | 6536 (0x1988) | - | - | `MPropertyFriendlyName`: "sequence override"<br />`MPropertySuppressExpr`: "mod == dota"<br />`MPropertySortPriority`: 500 |
| `m_bEnableClothSimulation` | [boolean](/cs2/api_reference/lua/base#boolean) | 6792 (0x1A88) | - | - | `MPropertyFriendlyName`: "Enable Cloth Simulation" |
| `m_bDisableClothGroundCollision` | [boolean](/cs2/api_reference/lua/base#boolean) | 6793 (0x1A89) | - | - | `MPropertyFriendlyName`: "Disable Cloth Ground Collision" |
| `m_ClothEffectName` | [string](/cs2/api_reference/lua/base#string) | 6794 (0x1A8A) | - | - | `MPropertyFriendlyName`: "With Cloth Effect"<br />`MPropertySortPriority`: 500 |
| `m_hOverrideMaterial` | [value.View](/cs2/api_reference/engine/value#valueview) | 6864 (0x1AD0) | - | - | `MPropertyStartGroup`: "Material"<br />`MPropertyFriendlyName`: "material override"<br />`MPropertySortPriority`: 600 |
| `m_bOverrideTranslucentMaterials` | [boolean](/cs2/api_reference/lua/base#boolean) | 6872 (0x1AD8) | - | - | `MPropertyFriendlyName`: "override translucent materials"<br />`MPropertySortPriority`: 600 |
| `m_MaterialVars` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialVariable\_t](/cs2/dumped_data/schema/particles/MaterialVariable_t)&gt; | 7256 (0x1C58) | - | - | `MPropertyFriendlyName`: "material variables"<br />`MPropertyAutoExpandSelf`<br />`MPropertySortPriority`: 600 |
| `m_nLOD` | [number](/cs2/api_reference/lua/base#number) | 8128 (0x1FC0) | - | - | `MPropertyFriendlyName`: "model LOD" |
| `m_EconSlotName` | [string](/cs2/api_reference/lua/base#string) | 8132 (0x1FC4) | - | - | `MPropertyFriendlyName`: "model override economy loadout slot type" |
| `m_bOriginalModel` | [boolean](/cs2/api_reference/lua/base#boolean) | 8388 (0x20C4) | - | - | `MPropertyFriendlyName`: "model override original model only (ignore shapeshift/hex/etc)" |
| `m_bSuppressTint` | [boolean](/cs2/api_reference/lua/base#boolean) | 8389 (0x20C5) | - | - | `MPropertyFriendlyName`: "suppress tinting of the model" |
| `m_nSubModelFieldType` | [RenderModelSubModelFieldType\_t](/cs2/dumped_data/schema/particles/RenderModelSubModelFieldType_t) | 8392 (0x20C8) | - | - | `MPropertyFriendlyName`: "SubModel Field Type" |
| `m_bDisableShadows` | [boolean](/cs2/api_reference/lua/base#boolean) | 8396 (0x20CC) | - | - | `MPropertyFriendlyName`: "disable shadows" |
| `m_bDisableDepthPrepass` | [boolean](/cs2/api_reference/lua/base#boolean) | 8397 (0x20CD) | - | - | `MPropertyFriendlyName`: "disable depth prepass" |
| `m_bAcceptsDecals` | [boolean](/cs2/api_reference/lua/base#boolean) | 8398 (0x20CE) | - | - | `MPropertyFriendlyName`: "accept decals" |
| `m_bForceDrawInterlevedWithSiblings` | [boolean](/cs2/api_reference/lua/base#boolean) | 8399 (0x20CF) | - | - | `MPropertyFriendlyName`: "forcedrawinterlevedwithsiblings" |
| `m_bDoNotDrawInParticlePass` | [boolean](/cs2/api_reference/lua/base#boolean) | 8400 (0x20D0) | - | - | `MPropertyFriendlyName`: "do not draw in particle pass" |
| `m_bAllowApproximateTransforms` | [boolean](/cs2/api_reference/lua/base#boolean) | 8401 (0x20D1) | - | - | `MPropertyFriendlyName`: "allow approximate transforms (cpu optimizaiton)" |
| `m_szRenderAttribute` | [string](/cs2/api_reference/lua/base#string) | 8402 (0x20D2) | - | - | `MPropertyFriendlyName`: "render attribute" |
| `m_nAlpha2Field` | [number](/cs2/api_reference/lua/base#number) | 9792 (0x2640) | - | - | `MPropertyFriendlyName`: "per-particle alpha scale attribute"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySortPriority`: 700 |
| `m_nColorBlendType` | [ParticleColorBlendType\_t](/cs2/dumped_data/schema/particleslib/ParticleColorBlendType_t) | 11552 (0x2D20) | - | - | `MPropertyFriendlyName`: "color blend type"<br />`MPropertySortPriority`: 700 |
| `m_strLightStyle` | [string](/cs2/api_reference/lua/base#string) | 11560 (0x2D28) | - | - | `MPropertyFriendlyName`: "light style"<br />`MPropertyAttributeEditor`: "VDataChoice( scripts/light\_styles.vdata )"<br />`MPropertySortPriority`: 700 |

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
| Deadlock | particles | [C\_OP\_RenderModels](/deadlock/dumped_data/schema/particles/C_OP_RenderModels) | class | differs |

