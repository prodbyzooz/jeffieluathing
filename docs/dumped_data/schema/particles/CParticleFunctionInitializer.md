> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleFunctionInitializer"
navbar: dynamic
asidebar: hide
---
# CParticleFunctionInitializer

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `488 (0x01E8)`
- Size bytes: `488`
- Parent: `CParticleFunction`
- Inherited fields: `16`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nAssociatedEmitterIndex` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "Associated emitter Index" |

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
| [C\_INIT\_AddVectorToVector](/cs2/dumped_data/schema/particles/C_INIT_AddVectorToVector) | - | particles | class |
| [C\_INIT\_AgeNoise](/cs2/dumped_data/schema/particles/C_INIT_AgeNoise) | - | particles | class |
| [C\_INIT\_ChaoticAttractor](/cs2/dumped_data/schema/particles/C_INIT_ChaoticAttractor) | - | particles | class |
| [C\_INIT\_CheckParticleForWater](/cs2/dumped_data/schema/particles/C_INIT_CheckParticleForWater) | - | particles | class |
| [C\_INIT\_ColorLitPerParticle](/cs2/dumped_data/schema/particles/C_INIT_ColorLitPerParticle) | - | particles | class |
| [C\_INIT\_CreateAlongPath](/cs2/dumped_data/schema/particles/C_INIT_CreateAlongPath) | - | particles | class |
| [C\_INIT\_CreateFromCPs](/cs2/dumped_data/schema/particles/C_INIT_CreateFromCPs) | - | particles | class |
| [C\_INIT\_CreateFromParentParticles](/cs2/dumped_data/schema/particles/C_INIT_CreateFromParentParticles) | - | particles | class |
| [C\_INIT\_CreateFromPlaneCache](/cs2/dumped_data/schema/particles/C_INIT_CreateFromPlaneCache) | - | particles | class |
| [C\_INIT\_CreateInEpitrochoid](/cs2/dumped_data/schema/particles/C_INIT_CreateInEpitrochoid) | - | particles | class |
| [C\_INIT\_CreateOnGrid](/cs2/dumped_data/schema/particles/C_INIT_CreateOnGrid) | - | particles | class |
| [C\_INIT\_CreateOnModel](/cs2/dumped_data/schema/particles/C_INIT_CreateOnModel) | - | particles | class |
| [C\_INIT\_CreateOnModelAtHeight](/cs2/dumped_data/schema/particles/C_INIT_CreateOnModelAtHeight) | - | particles | class |
| [C\_INIT\_CreateParticleImpulse](/cs2/dumped_data/schema/particles/C_INIT_CreateParticleImpulse) | - | particles | class |
| [C\_INIT\_CreatePhyllotaxis](/cs2/dumped_data/schema/particles/C_INIT_CreatePhyllotaxis) | - | particles | class |
| [C\_INIT\_CreateSequentialPath](/cs2/dumped_data/schema/particles/C_INIT_CreateSequentialPath) | - | particles | class |
| [C\_INIT\_CreateSequentialPathV2](/cs2/dumped_data/schema/particles/C_INIT_CreateSequentialPathV2) | - | particles | class |
| [C\_INIT\_CreateSpiralSphere](/cs2/dumped_data/schema/particles/C_INIT_CreateSpiralSphere) | - | particles | class |
| [C\_INIT\_CreateWithinBox](/cs2/dumped_data/schema/particles/C_INIT_CreateWithinBox) | - | particles | class |
| [C\_INIT\_CreateWithinCapsuleTransform](/cs2/dumped_data/schema/particles/C_INIT_CreateWithinCapsuleTransform) | - | particles | class |
| [C\_INIT\_CreateWithinCone](/cs2/dumped_data/schema/particles/C_INIT_CreateWithinCone) | - | particles | class |
| [C\_INIT\_CreateWithinSphereTransform](/cs2/dumped_data/schema/particles/C_INIT_CreateWithinSphereTransform) | - | particles | class |
| [C\_INIT\_CreationNoise](/cs2/dumped_data/schema/particles/C_INIT_CreationNoise) | - | particles | class |
| [C\_INIT\_DistanceCull](/cs2/dumped_data/schema/particles/C_INIT_DistanceCull) | - | particles | class |
| [C\_INIT\_DistanceToCPInit](/cs2/dumped_data/schema/particles/C_INIT_DistanceToCPInit) | - | particles | class |
| [C\_INIT\_DistanceToNeighborCull](/cs2/dumped_data/schema/particles/C_INIT_DistanceToNeighborCull) | - | particles | class |
| [C\_INIT\_GlobalScale](/cs2/dumped_data/schema/particles/C_INIT_GlobalScale) | - | particles | class |
| [C\_INIT\_InheritFromParentParticles](/cs2/dumped_data/schema/particles/C_INIT_InheritFromParentParticles) | - | particles | class |
| [C\_INIT\_InheritVelocity](/cs2/dumped_data/schema/particles/C_INIT_InheritVelocity) | - | particles | class |
| [C\_INIT\_InitFloat](/cs2/dumped_data/schema/particles/C_INIT_InitFloat) | - | particles | class |
| [C\_INIT\_InitFloatCollection](/cs2/dumped_data/schema/particles/C_INIT_InitFloatCollection) | - | particles | class |
| [C\_INIT\_InitFromCPSnapshot](/cs2/dumped_data/schema/particles/C_INIT_InitFromCPSnapshot) | - | particles | class |
| [C\_INIT\_InitFromParentKilled](/cs2/dumped_data/schema/particles/C_INIT_InitFromParentKilled) | - | particles | class |
| [C\_INIT\_InitFromVectorFieldSnapshot](/cs2/dumped_data/schema/particles/C_INIT_InitFromVectorFieldSnapshot) | - | particles | class |
| [C\_INIT\_InitialRepulsionVelocity](/cs2/dumped_data/schema/particles/C_INIT_InitialRepulsionVelocity) | - | particles | class |
| [C\_INIT\_InitialSequenceFromModel](/cs2/dumped_data/schema/particles/C_INIT_InitialSequenceFromModel) | - | particles | class |
| [C\_INIT\_InitialVelocityFromHitbox](/cs2/dumped_data/schema/particles/C_INIT_InitialVelocityFromHitbox) | - | particles | class |
| [C\_INIT\_InitialVelocityNoise](/cs2/dumped_data/schema/particles/C_INIT_InitialVelocityNoise) | - | particles | class |
| [C\_INIT\_InitSkinnedPositionFromCPSnapshot](/cs2/dumped_data/schema/particles/C_INIT_InitSkinnedPositionFromCPSnapshot) | - | particles | class |
| [C\_INIT\_InitVec](/cs2/dumped_data/schema/particles/C_INIT_InitVec) | - | particles | class |
| [C\_INIT\_InitVecCollection](/cs2/dumped_data/schema/particles/C_INIT_InitVecCollection) | - | particles | class |
| [C\_INIT\_LifespanFromVelocity](/cs2/dumped_data/schema/particles/C_INIT_LifespanFromVelocity) | - | particles | class |
| [C\_INIT\_ModelCull](/cs2/dumped_data/schema/particles/C_INIT_ModelCull) | - | particles | class |
| [C\_INIT\_MoveBetweenPoints](/cs2/dumped_data/schema/particles/C_INIT_MoveBetweenPoints) | - | particles | class |
| [C\_INIT\_NormalAlignToCP](/cs2/dumped_data/schema/particles/C_INIT_NormalAlignToCP) | - | particles | class |
| [C\_INIT\_NormalOffset](/cs2/dumped_data/schema/particles/C_INIT_NormalOffset) | - | particles | class |
| [C\_INIT\_OffsetVectorToVector](/cs2/dumped_data/schema/particles/C_INIT_OffsetVectorToVector) | - | particles | class |
| [C\_INIT\_Orient2DRelToCP](/cs2/dumped_data/schema/particles/C_INIT_Orient2DRelToCP) | - | particles | class |
| [C\_INIT\_PlaneCull](/cs2/dumped_data/schema/particles/C_INIT_PlaneCull) | - | particles | class |
| [C\_INIT\_PointList](/cs2/dumped_data/schema/particles/C_INIT_PointList) | - | particles | class |
| [C\_INIT\_PositionOffset](/cs2/dumped_data/schema/particles/C_INIT_PositionOffset) | - | particles | class |
| [C\_INIT\_PositionOffsetToCP](/cs2/dumped_data/schema/particles/C_INIT_PositionOffsetToCP) | - | particles | class |
| [C\_INIT\_PositionPlaceOnGround](/cs2/dumped_data/schema/particles/C_INIT_PositionPlaceOnGround) | - | particles | class |
| [C\_INIT\_PositionWarp](/cs2/dumped_data/schema/particles/C_INIT_PositionWarp) | - | particles | class |
| [C\_INIT\_PositionWarpScalar](/cs2/dumped_data/schema/particles/C_INIT_PositionWarpScalar) | - | particles | class |
| [C\_INIT\_QuantizeFloat](/cs2/dumped_data/schema/particles/C_INIT_QuantizeFloat) | - | particles | class |
| [C\_INIT\_RadiusFromCPObject](/cs2/dumped_data/schema/particles/C_INIT_RadiusFromCPObject) | - | particles | class |
| [C\_INIT\_RandomAlpha](/cs2/dumped_data/schema/particles/C_INIT_RandomAlpha) | - | particles | class |
| [C\_INIT\_RandomAlphaWindowThreshold](/cs2/dumped_data/schema/particles/C_INIT_RandomAlphaWindowThreshold) | - | particles | class |
| [C\_INIT\_RandomColor](/cs2/dumped_data/schema/particles/C_INIT_RandomColor) | - | particles | class |
| [C\_INIT\_RandomLifeTime](/cs2/dumped_data/schema/particles/C_INIT_RandomLifeTime) | - | particles | class |
| [C\_INIT\_RandomModelSequence](/cs2/dumped_data/schema/particles/C_INIT_RandomModelSequence) | - | particles | class |
| [C\_INIT\_RandomNamedModelElement](/cs2/dumped_data/schema/particles/C_INIT_RandomNamedModelElement) | - | particles | class |
| [C\_INIT\_RandomRadius](/cs2/dumped_data/schema/particles/C_INIT_RandomRadius) | - | particles | class |
| [C\_INIT\_RandomScalar](/cs2/dumped_data/schema/particles/C_INIT_RandomScalar) | - | particles | class |
| [C\_INIT\_RandomSecondSequence](/cs2/dumped_data/schema/particles/C_INIT_RandomSecondSequence) | - | particles | class |
| [C\_INIT\_RandomSequence](/cs2/dumped_data/schema/particles/C_INIT_RandomSequence) | - | particles | class |
| [C\_INIT\_RandomTrailLength](/cs2/dumped_data/schema/particles/C_INIT_RandomTrailLength) | - | particles | class |
| [C\_INIT\_RandomVector](/cs2/dumped_data/schema/particles/C_INIT_RandomVector) | - | particles | class |
| [C\_INIT\_RandomVectorComponent](/cs2/dumped_data/schema/particles/C_INIT_RandomVectorComponent) | - | particles | class |
| [C\_INIT\_RandomYawFlip](/cs2/dumped_data/schema/particles/C_INIT_RandomYawFlip) | - | particles | class |
| [C\_INIT\_RemapInitialDirectionToTransformToVector](/cs2/dumped_data/schema/particles/C_INIT_RemapInitialDirectionToTransformToVector) | - | particles | class |
| [C\_INIT\_RemapInitialTransformDirectionToRotation](/cs2/dumped_data/schema/particles/C_INIT_RemapInitialTransformDirectionToRotation) | - | particles | class |
| [C\_INIT\_RemapInitialVisibilityScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapInitialVisibilityScalar) | - | particles | class |
| [C\_INIT\_RemapNamedModelElementToScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapNamedModelElementToScalar) | - | particles | class |
| [C\_INIT\_RemapParticleCountToScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapParticleCountToScalar) | - | particles | class |
| [C\_INIT\_RemapQAnglesToRotation](/cs2/dumped_data/schema/particles/C_INIT_RemapQAnglesToRotation) | - | particles | class |
| [C\_INIT\_RemapScalarToVector](/cs2/dumped_data/schema/particles/C_INIT_RemapScalarToVector) | - | particles | class |
| [C\_INIT\_RemapTransformOrientationToRotations](/cs2/dumped_data/schema/particles/C_INIT_RemapTransformOrientationToRotations) | - | particles | class |
| [C\_INIT\_RemapTransformToVector](/cs2/dumped_data/schema/particles/C_INIT_RemapTransformToVector) | - | particles | class |
| [C\_INIT\_RingWave](/cs2/dumped_data/schema/particles/C_INIT_RingWave) | - | particles | class |
| [C\_INIT\_RtEnvCull](/cs2/dumped_data/schema/particles/C_INIT_RtEnvCull) | - | particles | class |
| [C\_INIT\_ScaleVelocity](/cs2/dumped_data/schema/particles/C_INIT_ScaleVelocity) | - | particles | class |
| [C\_INIT\_ScreenSpacePositionOfTarget](/cs2/dumped_data/schema/particles/C_INIT_ScreenSpacePositionOfTarget) | - | particles | class |
| [C\_INIT\_SequenceFromCP](/cs2/dumped_data/schema/particles/C_INIT_SequenceFromCP) | - | particles | class |
| [C\_INIT\_SequenceLifeTime](/cs2/dumped_data/schema/particles/C_INIT_SequenceLifeTime) | - | particles | class |
| [C\_INIT\_SetAttributeToScalarExpression](/cs2/dumped_data/schema/particles/C_INIT_SetAttributeToScalarExpression) | - | particles | class |
| [C\_INIT\_SetFloatAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_INIT_SetFloatAttributeToVectorExpression) | - | particles | class |
| [C\_INIT\_SetHitboxToClosest](/cs2/dumped_data/schema/particles/C_INIT_SetHitboxToClosest) | - | particles | class |
| [C\_INIT\_SetHitboxToModel](/cs2/dumped_data/schema/particles/C_INIT_SetHitboxToModel) | - | particles | class |
| [C\_INIT\_SetRigidAttachment](/cs2/dumped_data/schema/particles/C_INIT_SetRigidAttachment) | - | particles | class |
| [C\_INIT\_SetVectorAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_INIT_SetVectorAttributeToVectorExpression) | - | particles | class |
| [C\_INIT\_SkyVisCull](/cs2/dumped_data/schema/particles/C_INIT_SkyVisCull) | - | particles | class |
| [C\_INIT\_StatusEffect](/cs2/dumped_data/schema/particles/C_INIT_StatusEffect) | - | particles | class |
| [C\_INIT\_StatusEffectCitadel](/cs2/dumped_data/schema/particles/C_INIT_StatusEffectCitadel) | - | particles | class |
| [C\_INIT\_StatusEffectTf](/cs2/dumped_data/schema/particles/C_INIT_StatusEffectTf) | - | particles | class |
| [C\_INIT\_VelocityFromCP](/cs2/dumped_data/schema/particles/C_INIT_VelocityFromCP) | - | particles | class |
| [C\_INIT\_VelocityFromNormal](/cs2/dumped_data/schema/particles/C_INIT_VelocityFromNormal) | - | particles | class |
| [C\_INIT\_VelocityRadialRandom](/cs2/dumped_data/schema/particles/C_INIT_VelocityRadialRandom) | - | particles | class |
| [C\_INIT\_VelocityRandom](/cs2/dumped_data/schema/particles/C_INIT_VelocityRandom) | - | particles | class |
| [CGeneralRandomRotation](/cs2/dumped_data/schema/particles/CGeneralRandomRotation) | - | particles | class |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_Initializers` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleFunctionInitializer](/deadlock/dumped_data/schema/particles/CParticleFunctionInitializer) | class | differs |

