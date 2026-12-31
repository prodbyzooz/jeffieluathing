> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleFunctionRenderer"
navbar: dynamic
asidebar: hide
---
# CParticleFunctionRenderer

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `560 (0x0230)`
- Size bytes: `560`
- Parent: `CParticleFunction`
- Inherited fields: `16`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `VisibilityInputs` | [CParticleVisibilityInputs](/cs2/dumped_data/schema/particles/CParticleVisibilityInputs) | 480 (0x01E0) | - | - | `MPropertySortPriority`: -1 |
| `m_bCannotBeRefracted` | [boolean](/cs2/api_reference/lua/base#boolean) | 552 (0x0228) | - | - | `MPropertyStartGroup`: "Rendering filter"<br />`MPropertyFriendlyName`: "I cannot be refracted through refracting objects like water"<br />`MPropertySortPriority`: -1 |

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

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_Callback](/cs2/dumped_data/schema/particles/C_OP_Callback) | - | particles | class |
| [C\_OP\_ClientPhysics](/cs2/dumped_data/schema/particles/C_OP_ClientPhysics) | - | particles | class |
| [C\_OP\_CreateParticleSystemRenderer](/cs2/dumped_data/schema/particles/C_OP_CreateParticleSystemRenderer) | - | particles | class |
| [C\_OP\_GameDecalRenderer](/cs2/dumped_data/schema/particles/C_OP_GameDecalRenderer) | - | particles | class |
| [C\_OP\_GameLiquidSpill](/cs2/dumped_data/schema/particles/C_OP_GameLiquidSpill) | - | particles | class |
| [C\_OP\_RenderAsModels](/cs2/dumped_data/schema/particles/C_OP_RenderAsModels) | - | particles | class |
| [C\_OP\_RenderBlobs](/cs2/dumped_data/schema/particles/C_OP_RenderBlobs) | - | particles | class |
| [C\_OP\_RenderCables](/cs2/dumped_data/schema/particles/C_OP_RenderCables) | - | particles | class |
| [C\_OP\_RenderClientPhysicsImpulse](/cs2/dumped_data/schema/particles/C_OP_RenderClientPhysicsImpulse) | - | particles | class |
| [C\_OP\_RenderClothForce](/cs2/dumped_data/schema/particles/C_OP_RenderClothForce) | - | particles | class |
| [C\_OP\_RenderDeferredLight](/cs2/dumped_data/schema/particles/C_OP_RenderDeferredLight) | - | particles | class |
| [C\_OP\_RenderFlattenGrass](/cs2/dumped_data/schema/particles/C_OP_RenderFlattenGrass) | - | particles | class |
| [C\_OP\_RenderGpuImplicit](/cs2/dumped_data/schema/particles/C_OP_RenderGpuImplicit) | - | particles | class |
| [C\_OP\_RenderLightBeam](/cs2/dumped_data/schema/particles/C_OP_RenderLightBeam) | - | particles | class |
| [C\_OP\_RenderMaterialProxy](/cs2/dumped_data/schema/particles/C_OP_RenderMaterialProxy) | - | particles | class |
| [C\_OP\_RenderModels](/cs2/dumped_data/schema/particles/C_OP_RenderModels) | - | particles | class |
| [C\_OP\_RenderOmni2Light](/cs2/dumped_data/schema/particles/C_OP_RenderOmni2Light) | - | particles | class |
| [C\_OP\_RenderPoints](/cs2/dumped_data/schema/particles/C_OP_RenderPoints) | - | particles | class |
| [C\_OP\_RenderPostProcessing](/cs2/dumped_data/schema/particles/C_OP_RenderPostProcessing) | - | particles | class |
| [C\_OP\_RenderProjected](/cs2/dumped_data/schema/particles/C_OP_RenderProjected) | - | particles | class |
| [C\_OP\_RenderScreenShake](/cs2/dumped_data/schema/particles/C_OP_RenderScreenShake) | - | particles | class |
| [C\_OP\_RenderScreenVelocityRotate](/cs2/dumped_data/schema/particles/C_OP_RenderScreenVelocityRotate) | - | particles | class |
| [C\_OP\_RenderSimpleModelCollection](/cs2/dumped_data/schema/particles/C_OP_RenderSimpleModelCollection) | - | particles | class |
| [C\_OP\_RenderSound](/cs2/dumped_data/schema/particles/C_OP_RenderSound) | - | particles | class |
| [C\_OP\_RenderStandardLight](/cs2/dumped_data/schema/particles/C_OP_RenderStandardLight) | - | particles | class |
| [C\_OP\_RenderStatusEffect](/cs2/dumped_data/schema/particles/C_OP_RenderStatusEffect) | - | particles | class |
| [C\_OP\_RenderStatusEffectCitadel](/cs2/dumped_data/schema/particles/C_OP_RenderStatusEffectCitadel) | - | particles | class |
| [C\_OP\_RenderStatusEffectTf](/cs2/dumped_data/schema/particles/C_OP_RenderStatusEffectTf) | - | particles | class |
| [C\_OP\_RenderText](/cs2/dumped_data/schema/particles/C_OP_RenderText) | - | particles | class |
| [C\_OP\_RenderTreeShake](/cs2/dumped_data/schema/particles/C_OP_RenderTreeShake) | - | particles | class |
| [C\_OP\_RenderVolumetricEmitter](/cs2/dumped_data/schema/particles/C_OP_RenderVolumetricEmitter) | - | particles | class |
| [C\_OP\_RenderVRHapticEvent](/cs2/dumped_data/schema/particles/C_OP_RenderVRHapticEvent) | - | particles | class |
| [C\_OP\_WaterImpulseRenderer](/cs2/dumped_data/schema/particles/C_OP_WaterImpulseRenderer) | - | particles | class |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | - | particles | class |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_Renderers` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleFunctionRenderer](/deadlock/dumped_data/schema/particles/CParticleFunctionRenderer) | class | differs |

