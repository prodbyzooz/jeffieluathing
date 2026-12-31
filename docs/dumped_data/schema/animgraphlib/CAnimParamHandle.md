> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimParamHandle"
navbar: dynamic
asidebar: hide
---
# CAnimParamHandle

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `2 (0x02)`
- Size bytes: `2`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_type` | [AnimParamType\_t](/cs2/dumped_data/schema/animgraphlib/AnimParamType_t) | 0 (0x00) | - | - | - |
| `m_index` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterPosition` | animgraphlib | - |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterOrientation` | animgraphlib | - |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterPelvisOffset` | animgraphlib | - |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterCameraOnly` | animgraphlib | - |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterWeaponDepenetrationDistance` | animgraphlib | - |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterWeaponDepenetrationDelta` | animgraphlib | - |
| [CAimCameraUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | `m_hParameterCameraClearanceDistance` | animgraphlib | - |
| [CAimMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimMatrixUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CAnimParameterManagerUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimParameterManagerUpdater) | `m_indexToHandle` | animgraphlib | - |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_paramX` | animgraphlib | - |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_paramY` | animgraphlib | - |
| [CBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlendUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CBoneMaskUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBoneMaskUpdateNode) | `m_hBlendParameter` | animgraphlib | - |
| [CCycleControlClipUpdateNode](/cs2/dumped_data/schema/animgraphlib/CCycleControlClipUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CCycleControlUpdateNode](/cs2/dumped_data/schema/animgraphlib/CCycleControlUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CDampedPathAnimMotorUpdater](/cs2/dumped_data/schema/animgraphlib/CDampedPathAnimMotorUpdater) | `m_hAnticipationPosParam` | animgraphlib | - |
| [CDampedPathAnimMotorUpdater](/cs2/dumped_data/schema/animgraphlib/CDampedPathAnimMotorUpdater) | `m_hAnticipationHeadingParam` | animgraphlib | - |
| [CDampedValueUpdateItem](/cs2/dumped_data/schema/animgraphlib/CDampedValueUpdateItem) | `m_hParamIn` | animgraphlib | - |
| [CDampedValueUpdateItem](/cs2/dumped_data/schema/animgraphlib/CDampedValueUpdateItem) | `m_hParamOut` | animgraphlib | - |
| [CDirectionalBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CDirectionalBlendUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CExpressionActionUpdater](/cs2/dumped_data/schema/animgraphlib/CExpressionActionUpdater) | `m_hParam` | animgraphlib | - |
| [CFollowPathUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowPathUpdateNode) | `m_hParam` | animgraphlib | - |
| [CFollowTargetUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowTargetUpdateNode) | `m_hParameterPosition` | animgraphlib | - |
| [CFollowTargetUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowTargetUpdateNode) | `m_hParameterOrientation` | animgraphlib | - |
| [CFootAdjustmentUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootAdjustmentUpdateNode) | `m_facingTarget` | animgraphlib | - |
| [CFootPinningUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootPinningUpdateNode) | `m_params` | animgraphlib | - |
| [CHitReactUpdateNode](/cs2/dumped_data/schema/animgraphlib/CHitReactUpdateNode) | `m_triggerParam` | animgraphlib | - |
| [CHitReactUpdateNode](/cs2/dumped_data/schema/animgraphlib/CHitReactUpdateNode) | `m_hitBoneParam` | animgraphlib | - |
| [CHitReactUpdateNode](/cs2/dumped_data/schema/animgraphlib/CHitReactUpdateNode) | `m_hitOffsetParam` | animgraphlib | - |
| [CHitReactUpdateNode](/cs2/dumped_data/schema/animgraphlib/CHitReactUpdateNode) | `m_hitDirectionParam` | animgraphlib | - |
| [CHitReactUpdateNode](/cs2/dumped_data/schema/animgraphlib/CHitReactUpdateNode) | `m_hitStrengthParam` | animgraphlib | - |
| [CJumpHelperUpdateNode](/cs2/dumped_data/schema/animgraphlib/CJumpHelperUpdateNode) | `m_hTargetParam` | animgraphlib | - |
| [CLeanMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeanMatrixUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CLookAtUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLookAtUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CLookAtUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLookAtUpdateNode) | `m_weightParamIndex` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookHeading` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookHeadingNormalized` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookHeadingVelocity` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookPitch` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookDistance` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookDirection` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookTarget` | animgraphlib | - |
| [CLookComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CLookComponentUpdater) | `m_hLookTargetWorldSpace` | animgraphlib | - |
| [CMovementComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CMovementComponentUpdater) | `m_paramHandles` | animgraphlib | - |
| [CMoverUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMoverUpdateNode) | `m_hMoveVecParam` | animgraphlib | - |
| [CMoverUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMoverUpdateNode) | `m_hMoveHeadingParam` | animgraphlib | - |
| [CMoverUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMoverUpdateNode) | `m_hTurnToFaceParam` | animgraphlib | - |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_hTargetParam` | animgraphlib | - |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_hTargetPositionParam` | animgraphlib | - |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_hFallbackTargetPositionParam` | animgraphlib | - |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_hTargetOffsetParam` | animgraphlib | - |
| [CPlayerInputAnimMotorUpdater](/cs2/dumped_data/schema/animgraphlib/CPlayerInputAnimMotorUpdater) | `m_hAnticipationPosParam` | animgraphlib | - |
| [CPlayerInputAnimMotorUpdater](/cs2/dumped_data/schema/animgraphlib/CPlayerInputAnimMotorUpdater) | `m_hAnticipationHeadingParam` | animgraphlib | - |
| [CRemapValueUpdateItem](/cs2/dumped_data/schema/animgraphlib/CRemapValueUpdateItem) | `m_hParamIn` | animgraphlib | - |
| [CRemapValueUpdateItem](/cs2/dumped_data/schema/animgraphlib/CRemapValueUpdateItem) | `m_hParamOut` | animgraphlib | - |
| [CSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSelectorUpdateNode) | `m_hParameter` | animgraphlib | - |
| [CSetParameterActionUpdater](/cs2/dumped_data/schema/animgraphlib/CSetParameterActionUpdater) | `m_hParam` | animgraphlib | - |
| [CSlopeComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CSlopeComponentUpdater) | `m_hSlopeAngle` | animgraphlib | - |
| [CSlopeComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CSlopeComponentUpdater) | `m_hSlopeAngleFront` | animgraphlib | - |
| [CSlopeComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CSlopeComponentUpdater) | `m_hSlopeAngleSide` | animgraphlib | - |
| [CSlopeComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CSlopeComponentUpdater) | `m_hSlopeHeading` | animgraphlib | - |
| [CSlopeComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CSlopeComponentUpdater) | `m_hSlopeNormal` | animgraphlib | - |
| [CSlopeComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CSlopeComponentUpdater) | `m_hSlopeNormal_WorldSpace` | animgraphlib | - |
| [CSolveIKTargetHandle\_t](/cs2/dumped_data/schema/animgraphlib/CSolveIKTargetHandle_t) | `m_positionHandle` | animgraphlib | - |
| [CSolveIKTargetHandle\_t](/cs2/dumped_data/schema/animgraphlib/CSolveIKTargetHandle_t) | `m_orientationHandle` | animgraphlib | - |
| [CSpeedScaleUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSpeedScaleUpdateNode) | `m_paramIndex` | animgraphlib | - |
| [CStanceOverrideUpdateNode](/cs2/dumped_data/schema/animgraphlib/CStanceOverrideUpdateNode) | `m_hParameter` | animgraphlib | - |
| [CStanceScaleUpdateNode](/cs2/dumped_data/schema/animgraphlib/CStanceScaleUpdateNode) | `m_hParam` | animgraphlib | - |
| [CTargetSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetSelectorUpdateNode) | `m_hTargetPosition` | animgraphlib | - |
| [CTargetSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetSelectorUpdateNode) | `m_hTargetFacePositionParameter` | animgraphlib | - |
| [CTargetSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetSelectorUpdateNode) | `m_hMoveHeadingParameter` | animgraphlib | - |
| [CTargetSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetSelectorUpdateNode) | `m_hDesiredMoveHeadingParameter` | animgraphlib | - |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_hTargetPositionParameter` | animgraphlib | - |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_hTargetUpVectorParameter` | animgraphlib | - |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_hTargetFacePositionParameter` | animgraphlib | - |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_hMoveHeadingParameter` | animgraphlib | - |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_hDesiredMoveHeadingParameter` | animgraphlib | - |
| [ParamSpan\_t](/cs2/dumped_data/schema/animgraphlib/ParamSpan_t) | `m_hParam` | animgraphlib | - |
| [ScriptInfo\_t](/cs2/dumped_data/schema/animgraphlib/ScriptInfo_t) | `m_paramsModified` | animgraphlib | - |
| [TwoBoneIKSettings\_t](/cs2/dumped_data/schema/animgraphlib/TwoBoneIKSettings_t) | `m_hPositionParam` | animgraphlib | - |
| [TwoBoneIKSettings\_t](/cs2/dumped_data/schema/animgraphlib/TwoBoneIKSettings_t) | `m_hRotationParam` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimParamHandle](/deadlock/dumped_data/schema/animgraphlib/CAnimParamHandle) | class | differs |

