> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleFunctionOperator"
navbar: dynamic
asidebar: hide
---
# CParticleFunctionOperator

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `480 (0x01E0)`
- Size bytes: `480`
- Parent: `CParticleFunction`
- Inherited fields: `16`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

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
| [C\_OP\_AlphaDecay](/cs2/dumped_data/schema/particles/C_OP_AlphaDecay) | - | particles | class |
| [C\_OP\_BasicMovement](/cs2/dumped_data/schema/particles/C_OP_BasicMovement) | - | particles | class |
| [C\_OP\_CalculateVectorAttribute](/cs2/dumped_data/schema/particles/C_OP_CalculateVectorAttribute) | - | particles | class |
| [C\_OP\_ChladniWave](/cs2/dumped_data/schema/particles/C_OP_ChladniWave) | - | particles | class |
| [C\_OP\_ClampScalar](/cs2/dumped_data/schema/particles/C_OP_ClampScalar) | - | particles | class |
| [C\_OP\_ClampVector](/cs2/dumped_data/schema/particles/C_OP_ClampVector) | - | particles | class |
| [C\_OP\_ColorAdjustHSL](/cs2/dumped_data/schema/particles/C_OP_ColorAdjustHSL) | - | particles | class |
| [C\_OP\_ColorInterpolate](/cs2/dumped_data/schema/particles/C_OP_ColorInterpolate) | - | particles | class |
| [C\_OP\_ColorInterpolateRandom](/cs2/dumped_data/schema/particles/C_OP_ColorInterpolateRandom) | - | particles | class |
| [C\_OP\_ConnectParentParticleToNearest](/cs2/dumped_data/schema/particles/C_OP_ConnectParentParticleToNearest) | - | particles | class |
| [C\_OP\_ControlpointLight](/cs2/dumped_data/schema/particles/C_OP_ControlpointLight) | - | particles | class |
| [C\_OP\_CPOffsetToPercentageBetweenCPs](/cs2/dumped_data/schema/particles/C_OP_CPOffsetToPercentageBetweenCPs) | - | particles | class |
| [C\_OP\_Cull](/cs2/dumped_data/schema/particles/C_OP_Cull) | - | particles | class |
| [C\_OP\_CycleScalar](/cs2/dumped_data/schema/particles/C_OP_CycleScalar) | - | particles | class |
| [C\_OP\_CylindricalDistanceToTransform](/cs2/dumped_data/schema/particles/C_OP_CylindricalDistanceToTransform) | - | particles | class |
| [C\_OP\_DampenToCP](/cs2/dumped_data/schema/particles/C_OP_DampenToCP) | - | particles | class |
| [C\_OP\_Decay](/cs2/dumped_data/schema/particles/C_OP_Decay) | - | particles | class |
| [C\_OP\_DecayClampCount](/cs2/dumped_data/schema/particles/C_OP_DecayClampCount) | - | particles | class |
| [C\_OP\_DecayMaintainCount](/cs2/dumped_data/schema/particles/C_OP_DecayMaintainCount) | - | particles | class |
| [C\_OP\_DecayOffscreen](/cs2/dumped_data/schema/particles/C_OP_DecayOffscreen) | - | particles | class |
| [C\_OP\_DifferencePreviousParticle](/cs2/dumped_data/schema/particles/C_OP_DifferencePreviousParticle) | - | particles | class |
| [C\_OP\_Diffusion](/cs2/dumped_data/schema/particles/C_OP_Diffusion) | - | particles | class |
| [C\_OP\_DirectionBetweenVecsToVec](/cs2/dumped_data/schema/particles/C_OP_DirectionBetweenVecsToVec) | - | particles | class |
| [C\_OP\_DistanceBetweenTransforms](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenTransforms) | - | particles | class |
| [C\_OP\_DistanceBetweenVecs](/cs2/dumped_data/schema/particles/C_OP_DistanceBetweenVecs) | - | particles | class |
| [C\_OP\_DistanceCull](/cs2/dumped_data/schema/particles/C_OP_DistanceCull) | - | particles | class |
| [C\_OP\_DistanceToTransform](/cs2/dumped_data/schema/particles/C_OP_DistanceToTransform) | - | particles | class |
| [C\_OP\_DragRelativeToPlane](/cs2/dumped_data/schema/particles/C_OP_DragRelativeToPlane) | - | particles | class |
| [C\_OP\_EndCapDecay](/cs2/dumped_data/schema/particles/C_OP_EndCapDecay) | - | particles | class |
| [C\_OP\_EndCapTimedDecay](/cs2/dumped_data/schema/particles/C_OP_EndCapTimedDecay) | - | particles | class |
| [C\_OP\_EndCapTimedFreeze](/cs2/dumped_data/schema/particles/C_OP_EndCapTimedFreeze) | - | particles | class |
| [C\_OP\_FadeAndKill](/cs2/dumped_data/schema/particles/C_OP_FadeAndKill) | - | particles | class |
| [C\_OP\_FadeAndKillForTracers](/cs2/dumped_data/schema/particles/C_OP_FadeAndKillForTracers) | - | particles | class |
| [C\_OP\_FadeIn](/cs2/dumped_data/schema/particles/C_OP_FadeIn) | - | particles | class |
| [C\_OP\_FadeInSimple](/cs2/dumped_data/schema/particles/C_OP_FadeInSimple) | - | particles | class |
| [C\_OP\_FadeOut](/cs2/dumped_data/schema/particles/C_OP_FadeOut) | - | particles | class |
| [C\_OP\_FadeOutSimple](/cs2/dumped_data/schema/particles/C_OP_FadeOutSimple) | - | particles | class |
| [C\_OP\_GlobalLight](/cs2/dumped_data/schema/particles/C_OP_GlobalLight) | - | particles | class |
| [C\_OP\_InheritFromParentParticles](/cs2/dumped_data/schema/particles/C_OP_InheritFromParentParticles) | - | particles | class |
| [C\_OP\_InheritFromParentParticlesV2](/cs2/dumped_data/schema/particles/C_OP_InheritFromParentParticlesV2) | - | particles | class |
| [C\_OP\_InheritFromPeerSystem](/cs2/dumped_data/schema/particles/C_OP_InheritFromPeerSystem) | - | particles | class |
| [C\_OP\_InterpolateRadius](/cs2/dumped_data/schema/particles/C_OP_InterpolateRadius) | - | particles | class |
| [C\_OP\_LagCompensation](/cs2/dumped_data/schema/particles/C_OP_LagCompensation) | - | particles | class |
| [C\_OP\_LazyCullCompareFloat](/cs2/dumped_data/schema/particles/C_OP_LazyCullCompareFloat) | - | particles | class |
| [C\_OP\_LerpEndCapScalar](/cs2/dumped_data/schema/particles/C_OP_LerpEndCapScalar) | - | particles | class |
| [C\_OP\_LerpEndCapVector](/cs2/dumped_data/schema/particles/C_OP_LerpEndCapVector) | - | particles | class |
| [C\_OP\_LerpScalar](/cs2/dumped_data/schema/particles/C_OP_LerpScalar) | - | particles | class |
| [C\_OP\_LerpToInitialPosition](/cs2/dumped_data/schema/particles/C_OP_LerpToInitialPosition) | - | particles | class |
| [C\_OP\_LerpToOtherAttribute](/cs2/dumped_data/schema/particles/C_OP_LerpToOtherAttribute) | - | particles | class |
| [C\_OP\_LerpVector](/cs2/dumped_data/schema/particles/C_OP_LerpVector) | - | particles | class |
| [C\_OP\_LockPoints](/cs2/dumped_data/schema/particles/C_OP_LockPoints) | - | particles | class |
| [C\_OP\_LockToBone](/cs2/dumped_data/schema/particles/C_OP_LockToBone) | - | particles | class |
| [C\_OP\_LockToPointList](/cs2/dumped_data/schema/particles/C_OP_LockToPointList) | - | particles | class |
| [C\_OP\_LockToSavedSequentialPath](/cs2/dumped_data/schema/particles/C_OP_LockToSavedSequentialPath) | - | particles | class |
| [C\_OP\_LockToSavedSequentialPathV2](/cs2/dumped_data/schema/particles/C_OP_LockToSavedSequentialPathV2) | - | particles | class |
| [C\_OP\_MaintainSequentialPath](/cs2/dumped_data/schema/particles/C_OP_MaintainSequentialPath) | - | particles | class |
| [C\_OP\_MaxVelocity](/cs2/dumped_data/schema/particles/C_OP_MaxVelocity) | - | particles | class |
| [C\_OP\_ModelCull](/cs2/dumped_data/schema/particles/C_OP_ModelCull) | - | particles | class |
| [C\_OP\_ModelDampenMovement](/cs2/dumped_data/schema/particles/C_OP_ModelDampenMovement) | - | particles | class |
| [C\_OP\_MovementLoopInsideSphere](/cs2/dumped_data/schema/particles/C_OP_MovementLoopInsideSphere) | - | particles | class |
| [C\_OP\_MovementMaintainOffset](/cs2/dumped_data/schema/particles/C_OP_MovementMaintainOffset) | - | particles | class |
| [C\_OP\_MovementMoveAlongSkinnedCPSnapshot](/cs2/dumped_data/schema/particles/C_OP_MovementMoveAlongSkinnedCPSnapshot) | - | particles | class |
| [C\_OP\_MovementPlaceOnGround](/cs2/dumped_data/schema/particles/C_OP_MovementPlaceOnGround) | - | particles | class |
| [C\_OP\_MovementRigidAttachToCP](/cs2/dumped_data/schema/particles/C_OP_MovementRigidAttachToCP) | - | particles | class |
| [C\_OP\_MovementRotateParticleAroundAxis](/cs2/dumped_data/schema/particles/C_OP_MovementRotateParticleAroundAxis) | - | particles | class |
| [C\_OP\_MovementSkinnedPositionFromCPSnapshot](/cs2/dumped_data/schema/particles/C_OP_MovementSkinnedPositionFromCPSnapshot) | - | particles | class |
| [C\_OP\_MoveToHitbox](/cs2/dumped_data/schema/particles/C_OP_MoveToHitbox) | - | particles | class |
| [C\_OP\_Noise](/cs2/dumped_data/schema/particles/C_OP_Noise) | - | particles | class |
| [C\_OP\_NormalizeVector](/cs2/dumped_data/schema/particles/C_OP_NormalizeVector) | - | particles | class |
| [C\_OP\_NormalLock](/cs2/dumped_data/schema/particles/C_OP_NormalLock) | - | particles | class |
| [C\_OP\_Orient2DRelToCP](/cs2/dumped_data/schema/particles/C_OP_Orient2DRelToCP) | - | particles | class |
| [C\_OP\_OrientTo2dDirection](/cs2/dumped_data/schema/particles/C_OP_OrientTo2dDirection) | - | particles | class |
| [C\_OP\_OscillateScalar](/cs2/dumped_data/schema/particles/C_OP_OscillateScalar) | - | particles | class |
| [C\_OP\_OscillateScalarSimple](/cs2/dumped_data/schema/particles/C_OP_OscillateScalarSimple) | - | particles | class |
| [C\_OP\_OscillateVector](/cs2/dumped_data/schema/particles/C_OP_OscillateVector) | - | particles | class |
| [C\_OP\_OscillateVectorSimple](/cs2/dumped_data/schema/particles/C_OP_OscillateVectorSimple) | - | particles | class |
| [C\_OP\_PercentageBetweenTransformLerpCPs](/cs2/dumped_data/schema/particles/C_OP_PercentageBetweenTransformLerpCPs) | - | particles | class |
| [C\_OP\_PercentageBetweenTransforms](/cs2/dumped_data/schema/particles/C_OP_PercentageBetweenTransforms) | - | particles | class |
| [C\_OP\_PercentageBetweenTransformsVector](/cs2/dumped_data/schema/particles/C_OP_PercentageBetweenTransformsVector) | - | particles | class |
| [C\_OP\_PinParticleToCP](/cs2/dumped_data/schema/particles/C_OP_PinParticleToCP) | - | particles | class |
| [C\_OP\_PinRopeSegmentParticleToParent](/cs2/dumped_data/schema/particles/C_OP_PinRopeSegmentParticleToParent) | - | particles | class |
| [C\_OP\_PlaneCull](/cs2/dumped_data/schema/particles/C_OP_PlaneCull) | - | particles | class |
| [C\_OP\_PointVectorAtNextParticle](/cs2/dumped_data/schema/particles/C_OP_PointVectorAtNextParticle) | - | particles | class |
| [C\_OP\_PositionLock](/cs2/dumped_data/schema/particles/C_OP_PositionLock) | - | particles | class |
| [C\_OP\_QuantizeFloat](/cs2/dumped_data/schema/particles/C_OP_QuantizeFloat) | - | particles | class |
| [C\_OP\_RadiusDecay](/cs2/dumped_data/schema/particles/C_OP_RadiusDecay) | - | particles | class |
| [C\_OP\_RampScalarLinear](/cs2/dumped_data/schema/particles/C_OP_RampScalarLinear) | - | particles | class |
| [C\_OP\_RampScalarLinearSimple](/cs2/dumped_data/schema/particles/C_OP_RampScalarLinearSimple) | - | particles | class |
| [C\_OP\_RampScalarSpline](/cs2/dumped_data/schema/particles/C_OP_RampScalarSpline) | - | particles | class |
| [C\_OP\_RampScalarSplineSimple](/cs2/dumped_data/schema/particles/C_OP_RampScalarSplineSimple) | - | particles | class |
| [C\_OP\_ReadFromNeighboringParticle](/cs2/dumped_data/schema/particles/C_OP_ReadFromNeighboringParticle) | - | particles | class |
| [C\_OP\_ReinitializeScalarEndCap](/cs2/dumped_data/schema/particles/C_OP_ReinitializeScalarEndCap) | - | particles | class |
| [C\_OP\_RemapControlPointDirectionToVector](/cs2/dumped_data/schema/particles/C_OP_RemapControlPointDirectionToVector) | - | particles | class |
| [C\_OP\_RemapControlPointOrientationToRotation](/cs2/dumped_data/schema/particles/C_OP_RemapControlPointOrientationToRotation) | - | particles | class |
| [C\_OP\_RemapCPtoScalar](/cs2/dumped_data/schema/particles/C_OP_RemapCPtoScalar) | - | particles | class |
| [C\_OP\_RemapCPtoVector](/cs2/dumped_data/schema/particles/C_OP_RemapCPtoVector) | - | particles | class |
| [C\_OP\_RemapCPVelocityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapCPVelocityToVector) | - | particles | class |
| [C\_OP\_RemapCrossProductOfTwoVectorsToVector](/cs2/dumped_data/schema/particles/C_OP_RemapCrossProductOfTwoVectorsToVector) | - | particles | class |
| [C\_OP\_RemapDensityGradientToVectorAttribute](/cs2/dumped_data/schema/particles/C_OP_RemapDensityGradientToVectorAttribute) | - | particles | class |
| [C\_OP\_RemapDensityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapDensityToVector) | - | particles | class |
| [C\_OP\_RemapDirectionToCPToVector](/cs2/dumped_data/schema/particles/C_OP_RemapDirectionToCPToVector) | - | particles | class |
| [C\_OP\_RemapDistanceToLineSegmentBase](/cs2/dumped_data/schema/particles/C_OP_RemapDistanceToLineSegmentBase) | - | particles | class |
| [C\_OP\_RemapDotProductToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapDotProductToScalar) | - | particles | class |
| [C\_OP\_RemapGravityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapGravityToVector) | - | particles | class |
| [C\_OP\_RemapNamedModelElementEndCap](/cs2/dumped_data/schema/particles/C_OP_RemapNamedModelElementEndCap) | - | particles | class |
| [C\_OP\_RemapNamedModelElementOnceTimed](/cs2/dumped_data/schema/particles/C_OP_RemapNamedModelElementOnceTimed) | - | particles | class |
| [C\_OP\_RemapParticleCountOnScalarEndCap](/cs2/dumped_data/schema/particles/C_OP_RemapParticleCountOnScalarEndCap) | - | particles | class |
| [C\_OP\_RemapParticleCountToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapParticleCountToScalar) | - | particles | class |
| [C\_OP\_RemapScalar](/cs2/dumped_data/schema/particles/C_OP_RemapScalar) | - | particles | class |
| [C\_OP\_RemapScalarEndCap](/cs2/dumped_data/schema/particles/C_OP_RemapScalarEndCap) | - | particles | class |
| [C\_OP\_RemapScalarOnceTimed](/cs2/dumped_data/schema/particles/C_OP_RemapScalarOnceTimed) | - | particles | class |
| [C\_OP\_RemapSpeed](/cs2/dumped_data/schema/particles/C_OP_RemapSpeed) | - | particles | class |
| [C\_OP\_RemapTransformOrientationToRotations](/cs2/dumped_data/schema/particles/C_OP_RemapTransformOrientationToRotations) | - | particles | class |
| [C\_OP\_RemapTransformOrientationToYaw](/cs2/dumped_data/schema/particles/C_OP_RemapTransformOrientationToYaw) | - | particles | class |
| [C\_OP\_RemapTransformToVelocity](/cs2/dumped_data/schema/particles/C_OP_RemapTransformToVelocity) | - | particles | class |
| [C\_OP\_RemapTransformVisibilityToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapTransformVisibilityToScalar) | - | particles | class |
| [C\_OP\_RemapTransformVisibilityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapTransformVisibilityToVector) | - | particles | class |
| [C\_OP\_RemapVectorComponentToScalar](/cs2/dumped_data/schema/particles/C_OP_RemapVectorComponentToScalar) | - | particles | class |
| [C\_OP\_RemapVectortoCP](/cs2/dumped_data/schema/particles/C_OP_RemapVectortoCP) | - | particles | class |
| [C\_OP\_RemapVectorToRotations](/cs2/dumped_data/schema/particles/C_OP_RemapVectorToRotations) | - | particles | class |
| [C\_OP\_RemapVelocityToVector](/cs2/dumped_data/schema/particles/C_OP_RemapVelocityToVector) | - | particles | class |
| [C\_OP\_RemapVisibilityScalar](/cs2/dumped_data/schema/particles/C_OP_RemapVisibilityScalar) | - | particles | class |
| [C\_OP\_RestartAfterDuration](/cs2/dumped_data/schema/particles/C_OP_RestartAfterDuration) | - | particles | class |
| [C\_OP\_RotateVector](/cs2/dumped_data/schema/particles/C_OP_RotateVector) | - | particles | class |
| [C\_OP\_RtEnvCull](/cs2/dumped_data/schema/particles/C_OP_RtEnvCull) | - | particles | class |
| [C\_OP\_ScreenSpaceDistanceToEdge](/cs2/dumped_data/schema/particles/C_OP_ScreenSpaceDistanceToEdge) | - | particles | class |
| [C\_OP\_ScreenSpacePositionOfTarget](/cs2/dumped_data/schema/particles/C_OP_ScreenSpacePositionOfTarget) | - | particles | class |
| [C\_OP\_ScreenSpaceRotateTowardTarget](/cs2/dumped_data/schema/particles/C_OP_ScreenSpaceRotateTowardTarget) | - | particles | class |
| [C\_OP\_SequenceFromModel](/cs2/dumped_data/schema/particles/C_OP_SequenceFromModel) | - | particles | class |
| [C\_OP\_SetAttributeToScalarExpression](/cs2/dumped_data/schema/particles/C_OP_SetAttributeToScalarExpression) | - | particles | class |
| [C\_OP\_SetChildControlPoints](/cs2/dumped_data/schema/particles/C_OP_SetChildControlPoints) | - | particles | class |
| [C\_OP\_SetControlPointsToModelParticles](/cs2/dumped_data/schema/particles/C_OP_SetControlPointsToModelParticles) | - | particles | class |
| [C\_OP\_SetControlPointsToParticle](/cs2/dumped_data/schema/particles/C_OP_SetControlPointsToParticle) | - | particles | class |
| [C\_OP\_SetCPOrientationToDirection](/cs2/dumped_data/schema/particles/C_OP_SetCPOrientationToDirection) | - | particles | class |
| [C\_OP\_SetCPOrientationToGroundNormal](/cs2/dumped_data/schema/particles/C_OP_SetCPOrientationToGroundNormal) | - | particles | class |
| [C\_OP\_SetCPtoVector](/cs2/dumped_data/schema/particles/C_OP_SetCPtoVector) | - | particles | class |
| [C\_OP\_SetFloat](/cs2/dumped_data/schema/particles/C_OP_SetFloat) | - | particles | class |
| [C\_OP\_SetFloatAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetFloatAttributeToVectorExpression) | - | particles | class |
| [C\_OP\_SetFloatCollection](/cs2/dumped_data/schema/particles/C_OP_SetFloatCollection) | - | particles | class |
| [C\_OP\_SetFromCPSnapshot](/cs2/dumped_data/schema/particles/C_OP_SetFromCPSnapshot) | - | particles | class |
| [C\_OP\_SetPerChildControlPoint](/cs2/dumped_data/schema/particles/C_OP_SetPerChildControlPoint) | - | particles | class |
| [C\_OP\_SetPerChildControlPointFromAttribute](/cs2/dumped_data/schema/particles/C_OP_SetPerChildControlPointFromAttribute) | - | particles | class |
| [C\_OP\_SetToCP](/cs2/dumped_data/schema/particles/C_OP_SetToCP) | - | particles | class |
| [C\_OP\_SetUserEvent](/cs2/dumped_data/schema/particles/C_OP_SetUserEvent) | - | particles | class |
| [C\_OP\_SetVec](/cs2/dumped_data/schema/particles/C_OP_SetVec) | - | particles | class |
| [C\_OP\_SetVectorAttributeToVectorExpression](/cs2/dumped_data/schema/particles/C_OP_SetVectorAttributeToVectorExpression) | - | particles | class |
| [C\_OP\_SnapshotRigidSkinToBones](/cs2/dumped_data/schema/particles/C_OP_SnapshotRigidSkinToBones) | - | particles | class |
| [C\_OP\_SnapshotSkinToBones](/cs2/dumped_data/schema/particles/C_OP_SnapshotSkinToBones) | - | particles | class |
| [C\_OP\_TeleportBeam](/cs2/dumped_data/schema/particles/C_OP_TeleportBeam) | - | particles | class |
| [C\_OP\_UpdateLightSource](/cs2/dumped_data/schema/particles/C_OP_UpdateLightSource) | - | particles | class |
| [C\_OP\_VectorFieldSnapshot](/cs2/dumped_data/schema/particles/C_OP_VectorFieldSnapshot) | - | particles | class |
| [C\_OP\_VectorNoise](/cs2/dumped_data/schema/particles/C_OP_VectorNoise) | - | particles | class |
| [C\_OP\_VelocityDecay](/cs2/dumped_data/schema/particles/C_OP_VelocityDecay) | - | particles | class |
| [C\_OP\_VelocityMatchingForce](/cs2/dumped_data/schema/particles/C_OP_VelocityMatchingForce) | - | particles | class |
| [CGeneralSpin](/cs2/dumped_data/schema/particles/CGeneralSpin) | - | particles | class |
| [CParticleFunctionPreEmission](/cs2/dumped_data/schema/particles/CParticleFunctionPreEmission) | - | particles | class |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_Operators` | particles | - |
| [CSpinUpdateBase](/cs2/dumped_data/schema/particles/CSpinUpdateBase) | - | particles | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleFunctionOperator](/deadlock/dumped_data/schema/particles/CParticleFunctionOperator) | class | identical |

