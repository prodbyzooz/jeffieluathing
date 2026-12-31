> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncMover"
navbar: dynamic
asidebar: hide
---
# CFuncMover

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `2880 (0x0B40)`
- Size bytes: `2880`
- Parent: `CBaseModelEntity`
- Inherited fields: `131`
- Product: Counter-Strike 2

## Inheritance

- [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iszPathName` | [string](/cs2/api_reference/lua/base#string) | 2128 (0x0850) | - | - | - |
| `m_hPathMover` | [value.View](/cs2/api_reference/engine/value#valueview) | 2136 (0x0858) | - | - | - |
| `m_hPrevPathMover` | [value.View](/cs2/api_reference/engine/value#valueview) | 2140 (0x085C) | - | - | - |
| `m_iszPathNodeStart` | [string](/cs2/api_reference/lua/base#string) | 2144 (0x0860) | - | - | - |
| `m_iszPathNodeEnd` | [string](/cs2/api_reference/lua/base#string) | 2152 (0x0868) | - | - | - |
| `m_bIgnoreEndNode` | [boolean](/cs2/api_reference/lua/base#boolean) | 2160 (0x0870) | - | - | - |
| `m_eMoveType` | [CFuncMover.Move\_t](/cs2/dumped_data/schema/server/CFuncMover::Move_t) | 2164 (0x0874) | - | - | - |
| `m_bIsReversing` | [boolean](/cs2/api_reference/lua/base#boolean) | 2168 (0x0878) | - | - | - |
| `m_flStartSpeed` | [number](/cs2/api_reference/lua/base#number) | 2172 (0x087C) | - | - | - |
| `m_flPathLocation` | [number](/cs2/api_reference/lua/base#number) | 2176 (0x0880) | - | - | - |
| `m_flT` | [number](/cs2/api_reference/lua/base#number) | 2180 (0x0884) | - | - | - |
| `m_nCurrentNodeIndex` | [number](/cs2/api_reference/lua/base#number) | 2184 (0x0888) | - | - | - |
| `m_nPreviousNodeIndex` | [number](/cs2/api_reference/lua/base#number) | 2188 (0x088C) | - | - | - |
| `m_eSolidType` | [SolidType\_t](/cs2/dumped_data/schema/server/SolidType_t) | 2192 (0x0890) | - | - | - |
| `m_bIsMoving` | [boolean](/cs2/api_reference/lua/base#boolean) | 2193 (0x0891) | - | - | - |
| `m_flTimeToReachMaxSpeed` | [number](/cs2/api_reference/lua/base#number) | 2196 (0x0894) | - | - | - |
| `m_flDistanceToReachMaxSpeed` | [number](/cs2/api_reference/lua/base#number) | 2200 (0x0898) | - | - | - |
| `m_flTimeToReachZeroSpeed` | [number](/cs2/api_reference/lua/base#number) | 2204 (0x089C) | - | - | - |
| `m_flComputedDistanceToReachMaxSpeed` | [number](/cs2/api_reference/lua/base#number) | 2208 (0x08A0) | - | - | - |
| `m_flComputedDistanceToReachZeroSpeed` | [number](/cs2/api_reference/lua/base#number) | 2212 (0x08A4) | - | - | - |
| `m_flStartCurveScale` | [number](/cs2/api_reference/lua/base#number) | 2216 (0x08A8) | - | - | - |
| `m_flStopCurveScale` | [number](/cs2/api_reference/lua/base#number) | 2220 (0x08AC) | - | - | - |
| `m_flDistanceToReachZeroSpeed` | [number](/cs2/api_reference/lua/base#number) | 2224 (0x08B0) | - | - | - |
| `m_flTimeMovementStart` | [number](/cs2/api_reference/lua/base#number) | 2228 (0x08B4) | - | - | - |
| `m_flTimeMovementStop` | [number](/cs2/api_reference/lua/base#number) | 2232 (0x08B8) | - | - | - |
| `m_hStopAtNode` | [value.View](/cs2/api_reference/engine/value#valueview) | 2236 (0x08BC) | - | - | - |
| `m_flPathLocationToBeginStop` | [number](/cs2/api_reference/lua/base#number) | 2240 (0x08C0) | - | - | - |
| `m_flPathLocationStart` | [number](/cs2/api_reference/lua/base#number) | 2244 (0x08C4) | - | - | - |
| `m_flBeginStopT` | [number](/cs2/api_reference/lua/base#number) | 2248 (0x08C8) | - | - | - |
| `m_iszStartForwardSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2256 (0x08D0) | - | - | - |
| `m_iszLoopForwardSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2264 (0x08D8) | - | - | - |
| `m_iszStopForwardSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2272 (0x08E0) | - | - | - |
| `m_iszStartReverseSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2280 (0x08E8) | - | - | - |
| `m_iszLoopReverseSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2288 (0x08F0) | - | - | - |
| `m_iszStopReverseSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2296 (0x08F8) | - | - | - |
| `m_iszArriveAtDestinationSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 2304 (0x0900) | - | - | - |
| `m_OnMovementEnd` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2336 (0x0920) | - | - | - |
| `m_bStartAtClosestPoint` | [boolean](/cs2/api_reference/lua/base#boolean) | 2360 (0x0938) | - | - | - |
| `m_bStartAtEnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 2361 (0x0939) | - | - | - |
| `m_bStartFollowingClosestMover` | [boolean](/cs2/api_reference/lua/base#boolean) | 2362 (0x093A) | - | - | - |
| `m_flStartFollowingClosestMoverWhenWithinDistance` | [number](/cs2/api_reference/lua/base#number) | 2364 (0x093C) | - | - | - |
| `m_flStartFollowingClosestMoverWhenOutsideDistance` | [number](/cs2/api_reference/lua/base#number) | 2368 (0x0940) | - | - | - |
| `m_eOrientationUpdate` | [CFuncMover.OrientationUpdate\_t](/cs2/dumped_data/schema/server/CFuncMover::OrientationUpdate_t) | 2372 (0x0944) | - | - | - |
| `m_flTimeStartOrientationChange` | [number](/cs2/api_reference/lua/base#number) | 2376 (0x0948) | - | - | - |
| `m_flTimeToBlendToNewOrientation` | [number](/cs2/api_reference/lua/base#number) | 2380 (0x094C) | - | - | - |
| `m_flDurationBlendToNewOrientationRan` | [number](/cs2/api_reference/lua/base#number) | 2384 (0x0950) | - | - | - |
| `m_bCreateMovableNavMesh` | [boolean](/cs2/api_reference/lua/base#boolean) | 2388 (0x0954) | - | - | - |
| `m_bCreateMovableSurfaceGraph` | [boolean](/cs2/api_reference/lua/base#boolean) | 2389 (0x0955) | - | - | - |
| `m_bAllowMovableNavMeshDockingOnEntireEntity` | [boolean](/cs2/api_reference/lua/base#boolean) | 2390 (0x0956) | - | - | - |
| `m_OnNodePassed` | [value.View](/cs2/api_reference/engine/value#valueview) | 2392 (0x0958) | - | - | - |
| `m_iszOrientationMatchEntityName` | [string](/cs2/api_reference/lua/base#string) | 2424 (0x0978) | - | - | - |
| `m_hOrientationMatchEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 2432 (0x0980) | - | - | - |
| `m_vLerpToNewPosStartWS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2436 (0x0984) | - | - | - |
| `m_flLerpToPositionTargetT` | [number](/cs2/api_reference/lua/base#number) | 2448 (0x0990) | - | - | - |
| `m_flLerpToPositionT` | [number](/cs2/api_reference/lua/base#number) | 2452 (0x0994) | - | - | - |
| `m_flLerpToPositionDeltaT` | [number](/cs2/api_reference/lua/base#number) | 2456 (0x0998) | - | - | - |
| `m_hTransitionSourcePath` | [value.View](/cs2/api_reference/engine/value#valueview) | 2460 (0x099C) | - | - | - |
| `m_flTransitionSourceT` | [number](/cs2/api_reference/lua/base#number) | 2464 (0x09A0) | - | - | - |
| `m_flTransitionSourcePathLocation` | [number](/cs2/api_reference/lua/base#number) | 2468 (0x09A4) | - | - | - |
| `m_iszTransitionSourcePathNodeStart` | [string](/cs2/api_reference/lua/base#string) | 2472 (0x09A8) | - | - | - |
| `m_bStoppedDuringTransition` | [boolean](/cs2/api_reference/lua/base#boolean) | 2480 (0x09B0) | - | - | - |
| `m_OnLerpToPositionComplete` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2488 (0x09B8) | - | - | - |
| `m_bIsPaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 2512 (0x09D0) | - | - | - |
| `m_eTransitionedToPathNodeAction` | [CFuncMover.TransitionToPathNodeAction\_t](/cs2/dumped_data/schema/server/CFuncMover::TransitionToPathNodeAction_t) | 2516 (0x09D4) | - | - | - |
| `m_qTransitionSourceOrientation` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 2528 (0x09E0) | - | - | - |
| `m_nDelayedTeleportToNode` | [number](/cs2/api_reference/lua/base#number) | 2544 (0x09F0) | - | - | - |
| `m_bIsImGuiLogging` | [boolean](/cs2/api_reference/lua/base#boolean) | 2548 (0x09F4) | - | - | - |
| `m_bIsImGuiEntTextLogging` | [boolean](/cs2/api_reference/lua/base#boolean) | 2549 (0x09F5) | - | - | - |
| `m_flSpeed` | [number](/cs2/api_reference/lua/base#number) | 2552 (0x09F8) | - | - | - |
| `m_hFollowEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 2556 (0x09FC) | - | - | - |
| `m_flFollowDistance` | [number](/cs2/api_reference/lua/base#number) | 2560 (0x0A00) | - | - | - |
| `m_flFollowMinimumSpeed` | [number](/cs2/api_reference/lua/base#number) | 2564 (0x0A04) | - | - | - |
| `m_flCurFollowEntityT` | [number](/cs2/api_reference/lua/base#number) | 2568 (0x0A08) | - | - | - |
| `m_flCurFollowSpeed` | [number](/cs2/api_reference/lua/base#number) | 2572 (0x0A0C) | - | - | - |
| `m_strOrientationFaceEntityName` | [string](/cs2/api_reference/lua/base#string) | 2576 (0x0A10) | - | - | - |
| `m_hOrientationFaceEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 2584 (0x0A18) | - | - | - |
| `m_OnStart` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2592 (0x0A20) | - | - | - |
| `m_OnStartForward` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2616 (0x0A38) | - | - | - |
| `m_OnStartReverse` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2640 (0x0A50) | - | - | - |
| `m_OnStop` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2664 (0x0A68) | - | - | - |
| `m_OnStopped` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2688 (0x0A80) | - | - | - |
| `m_bNextNodeReturnsCurrent` | [boolean](/cs2/api_reference/lua/base#boolean) | 2712 (0x0A98) | - | - | - |
| `m_bStartedMoving` | [boolean](/cs2/api_reference/lua/base#boolean) | 2713 (0x0A99) | - | - | - |
| `m_eFollowEntityDirection` | [CFuncMover.FollowEntityDirection\_t](/cs2/dumped_data/schema/server/CFuncMover::FollowEntityDirection_t) | 2744 (0x0AB8) | - | - | - |
| `m_hFollowMover` | [value.View](/cs2/api_reference/engine/value#valueview) | 2748 (0x0ABC) | - | - | - |
| `m_iszFollowEntityName` | [string](/cs2/api_reference/lua/base#string) | 2752 (0x0AC0) | - | - | - |
| `m_iszFollowMoverEntityName` | [string](/cs2/api_reference/lua/base#string) | 2760 (0x0AC8) | - | - | - |
| `m_flFollowMoverDistance` | [number](/cs2/api_reference/lua/base#number) | 2768 (0x0AD0) | - | - | - |
| `m_flFollowMoverRatio` | [number](/cs2/api_reference/lua/base#number) | 2772 (0x0AD4) | - | - | - |
| `m_flFollowMoverCalculatedDistance` | [number](/cs2/api_reference/lua/base#number) | 2776 (0x0AD8) | - | - | - |
| `m_flFollowMoverSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 2780 (0x0ADC) | - | - | - |
| `m_nFollowMoverConstraintPriority` | [number](/cs2/api_reference/lua/base#number) | 2784 (0x0AE0) | - | - | - |
| `m_vecFollowMoverCouplerRange` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 2788 (0x0AE4) | - | - | - |
| `m_bFollowConstraintsInitialized` | [boolean](/cs2/api_reference/lua/base#boolean) | 2796 (0x0AEC) | - | - | - |
| `m_eFollowConstraint` | [CFuncMover.FollowConstraint\_t](/cs2/dumped_data/schema/server/CFuncMover::FollowConstraint_t) | 2800 (0x0AF0) | - | - | - |
| `m_flFollowMoverSpeed` | [number](/cs2/api_reference/lua/base#number) | 2804 (0x0AF4) | - | - | - |
| `m_flFollowMoverVelocity` | [number](/cs2/api_reference/lua/base#number) | 2808 (0x0AF8) | - | - | - |
| `m_nTickMovementRan` | [number](/cs2/api_reference/lua/base#number) | 2812 (0x0AFC) | - | - | - |
| `m_movementSummary` | [FuncMoverMovementSummary\_t](/cs2/dumped_data/schema/server/FuncMoverMovementSummary_t) | 2816 (0x0B00) | - | - | - |
| `m_bStopFromBeginStopTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 2848 (0x0B20) | - | - | - |
| `m_bQueueStop` | [boolean](/cs2/api_reference/lua/base#boolean) | 2849 (0x0B21) | - | - | - |
| `m_bQueueStopMoving` | [boolean](/cs2/api_reference/lua/base#boolean) | 2850 (0x0B22) | - | - | - |
| `m_bQueueSetupPathMover` | [boolean](/cs2/api_reference/lua/base#boolean) | 2851 (0x0B23) | - | - | - |
| `m_ePathRebuildStrategy` | [CFuncMover.PathRebuildStrategy\_t](/cs2/dumped_data/schema/server/CFuncMover::PathRebuildStrategy_t) | 2852 (0x0B24) | - | - | - |
| `m_eFindFollowMoverStrategy` | [CFuncMover.FindFollowMoverStrategy\_t](/cs2/dumped_data/schema/server/CFuncMover::FindFollowMoverStrategy_t) | 2856 (0x0B28) | - | - | - |
| `m_bDisableDecelerationToStop` | [boolean](/cs2/api_reference/lua/base#boolean) | 2860 (0x0B2C) | - | - | - |
| `m_vOffsetFromPath` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2864 (0x0B30) | - | - | - |

## Inherited Fields From CEntityInstance

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iszPrivateVScripts` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_pEntity` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 16 (0x10) | - | - | - |
| `m_CScriptComponent` | [CScriptComponent](/cs2/dumped_data/schema/entity2/CScriptComponent)? | 40 (0x28) | - | - | - |

## Inherited Fields From CBaseEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CBodyComponent` | [CBodyComponent](/cs2/dumped_data/schema/server/CBodyComponent)? | 48 (0x30) | - | - | - |
| `m_NetworkTransmitComponent` | [CNetworkTransmitComponent](/cs2/dumped_data/schema/server/CNetworkTransmitComponent) | 56 (0x38) | - | - | - |
| `m_aThinkFunctions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[thinkfunc\_t](/cs2/dumped_data/schema/server/thinkfunc_t)&gt; | 584 (0x0248) | - | - | - |
| `m_iCurrentThinkContext` | [number](/cs2/api_reference/lua/base#number) | 608 (0x0260) | - | - | `MNotSaved` |
| `m_nLastThinkTick` | [number](/cs2/api_reference/lua/base#number) | 612 (0x0264) | - | - | - |
| `m_bDisabledContextThinks` | [boolean](/cs2/api_reference/lua/base#boolean) | 616 (0x0268) | - | - | - |
| `m_isSteadyState` | [value.View](/cs2/api_reference/engine/value#valueview) | 632 (0x0278) | - | - | `MNotSaved` |
| `m_lastNetworkChange` | [number](/cs2/api_reference/lua/base#number) | 640 (0x0280) | - | - | `MNotSaved` |
| `m_think` | [value.View](/cs2/api_reference/engine/value#valueview) | 648 (0x0288) | - | - | - |
| `m_ResponseContexts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ResponseContext\_t](/cs2/dumped_data/schema/server/ResponseContext_t)&gt; | 656 (0x0290) | - | - | - |
| `m_iszResponseContext` | [string](/cs2/api_reference/lua/base#string) | 680 (0x02A8) | - | - | - |
| `m_pfnTouch` | [value.View](/cs2/api_reference/engine/value#valueview) | 688 (0x02B0) | - | - | - |
| `m_pfnUse` | [value.View](/cs2/api_reference/engine/value#valueview) | 696 (0x02B8) | - | - | - |
| `m_pfnBlocked` | [value.View](/cs2/api_reference/engine/value#valueview) | 704 (0x02C0) | - | - | - |
| `m_pfnMoveDone` | [value.View](/cs2/api_reference/engine/value#valueview) | 712 (0x02C8) | - | - | - |
| `m_iHealth` | [number](/cs2/api_reference/lua/base#number) | 720 (0x02D0) | - | - | - |
| `m_iMaxHealth` | [number](/cs2/api_reference/lua/base#number) | 724 (0x02D4) | - | - | - |
| `m_lifeState` | [number](/cs2/api_reference/lua/base#number) | 728 (0x02D8) | - | - | - |
| `m_flDamageAccumulator` | [number](/cs2/api_reference/lua/base#number) | 732 (0x02DC) | - | - | - |
| `m_bTakesDamage` | [boolean](/cs2/api_reference/lua/base#boolean) | 736 (0x02E0) | - | - | - |
| `m_nTakeDamageFlags` | [TakeDamageFlags\_t](/cs2/dumped_data/schema/server/TakeDamageFlags_t) | 744 (0x02E8) | - | - | - |
| `m_nPlatformType` | [EntityPlatformTypes\_t](/cs2/dumped_data/schema/server/EntityPlatformTypes_t) | 752 (0x02F0) | - | - | - |
| `m_MoveCollide` | [MoveCollide\_t](/cs2/dumped_data/schema/server/MoveCollide_t) | 754 (0x02F2) | - | - | - |
| `m_MoveType` | [MoveType\_t](/cs2/dumped_data/schema/server/MoveType_t) | 755 (0x02F3) | - | - | - |
| `m_nPreviouslySetMoveType` | [MoveType\_t](/cs2/dumped_data/schema/server/MoveType_t) | 756 (0x02F4) | - | - | - |
| `m_nActualMoveType` | [MoveType\_t](/cs2/dumped_data/schema/server/MoveType_t) | 757 (0x02F5) | - | - | - |
| `m_nWaterTouch` | [number](/cs2/api_reference/lua/base#number) | 758 (0x02F6) | - | - | `MNotSaved` |
| `m_nSlimeTouch` | [number](/cs2/api_reference/lua/base#number) | 759 (0x02F7) | - | - | `MNotSaved` |
| `m_bRestoreInHierarchy` | [boolean](/cs2/api_reference/lua/base#boolean) | 760 (0x02F8) | - | - | - |
| `m_target` | [string](/cs2/api_reference/lua/base#string) | 768 (0x0300) | - | - | - |
| `m_hDamageFilter` | [value.View](/cs2/api_reference/engine/value#valueview) | 776 (0x0308) | - | - | - |
| `m_iszDamageFilterName` | [string](/cs2/api_reference/lua/base#string) | 784 (0x0310) | - | - | - |
| `m_flMoveDoneTime` | [number](/cs2/api_reference/lua/base#number) | 792 (0x0318) | - | - | - |
| `m_nSubclassID` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 796 (0x031C) | - | - | - |
| `m_flAnimTime` | [number](/cs2/api_reference/lua/base#number) | 808 (0x0328) | - | - | `MKV3TransferSaveOpsForField`: "GetEngineTimeSaveRestoreOps" |
| `m_flSimulationTime` | [number](/cs2/api_reference/lua/base#number) | 812 (0x032C) | - | - | `MKV3TransferSaveOpsForField`: "GetEngineTimeSaveRestoreOps" |
| `m_flCreateTime` | [number](/cs2/api_reference/lua/base#number) | 816 (0x0330) | - | - | - |
| `m_bClientSideRagdoll` | [boolean](/cs2/api_reference/lua/base#boolean) | 820 (0x0334) | - | - | - |
| `m_ubInterpolationFrame` | [number](/cs2/api_reference/lua/base#number) | 821 (0x0335) | - | - | - |
| `m_vPrevVPhysicsUpdatePos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 824 (0x0338) | - | - | - |
| `m_iTeamNum` | [number](/cs2/api_reference/lua/base#number) | 836 (0x0344) | - | - | - |
| `m_iGlobalname` | [string](/cs2/api_reference/lua/base#string) | 840 (0x0348) | - | - | `MSaveBehavior` |
| `m_iSentToClients` | [number](/cs2/api_reference/lua/base#number) | 848 (0x0350) | - | - | `MNotSaved` |
| `m_sUniqueHammerID` | [string](/cs2/api_reference/lua/base#string) | 856 (0x0358) | - | - | - |
| `m_spawnflags` | [number](/cs2/api_reference/lua/base#number) | 864 (0x0360) | - | - | - |
| `m_nNextThinkTick` | [number](/cs2/api_reference/lua/base#number) | 868 (0x0364) | - | - | - |
| `m_nSimulationTick` | [number](/cs2/api_reference/lua/base#number) | 872 (0x0368) | - | - | `MKV3TransferSaveOpsForField`: "GetEngineTickSaveRestoreOps" |
| `m_OnKilled` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 880 (0x0370) | - | - | - |
| `m_fFlags` | [number](/cs2/api_reference/lua/base#number) | 904 (0x0388) | - | - | - |
| `m_vecAbsVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 908 (0x038C) | - | - | - |
| `m_vecVelocity` | [CNetworkVelocityVector](/cs2/dumped_data/schema/server/CNetworkVelocityVector) | 920 (0x0398) | - | - | - |
| `m_vecBaseVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 968 (0x03C8) | - | - | - |
| `m_nPushEnumCount` | [number](/cs2/api_reference/lua/base#number) | 980 (0x03D4) | - | - | `MNotSaved` |
| `m_pCollision` | [CCollisionProperty](/cs2/dumped_data/schema/server/CCollisionProperty)? | 984 (0x03D8) | - | - | `MNotSaved` |
| `m_hEffectEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 992 (0x03E0) | - | - | - |
| `m_hOwnerEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 996 (0x03E4) | - | - | - |
| `m_fEffects` | [number](/cs2/api_reference/lua/base#number) | 1000 (0x03E8) | - | - | - |
| `m_hGroundEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 1004 (0x03EC) | - | - | - |
| `m_nGroundBodyIndex` | [number](/cs2/api_reference/lua/base#number) | 1008 (0x03F0) | - | - | - |
| `m_flFriction` | [number](/cs2/api_reference/lua/base#number) | 1012 (0x03F4) | - | - | - |
| `m_flElasticity` | [number](/cs2/api_reference/lua/base#number) | 1016 (0x03F8) | - | - | - |
| `m_flGravityScale` | [number](/cs2/api_reference/lua/base#number) | 1020 (0x03FC) | - | - | - |
| `m_flTimeScale` | [number](/cs2/api_reference/lua/base#number) | 1024 (0x0400) | - | - | - |
| `m_flWaterLevel` | [number](/cs2/api_reference/lua/base#number) | 1028 (0x0404) | - | - | - |
| `m_bGravityDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1032 (0x0408) | - | - | - |
| `m_bAnimatedEveryTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 1033 (0x0409) | - | - | - |
| `m_flActualGravityScale` | [number](/cs2/api_reference/lua/base#number) | 1036 (0x040C) | - | - | - |
| `m_bGravityActuallyDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1040 (0x0410) | - | - | - |
| `m_bDisableLowViolence` | [boolean](/cs2/api_reference/lua/base#boolean) | 1041 (0x0411) | - | - | - |
| `m_nWaterType` | [number](/cs2/api_reference/lua/base#number) | 1042 (0x0412) | - | - | - |
| `m_iEFlags` | [number](/cs2/api_reference/lua/base#number) | 1044 (0x0414) | - | - | - |
| `m_OnUser1` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1048 (0x0418) | - | - | - |
| `m_OnUser2` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1072 (0x0430) | - | - | - |
| `m_OnUser3` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1096 (0x0448) | - | - | - |
| `m_OnUser4` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1120 (0x0460) | - | - | - |
| `m_iInitialTeamNum` | [number](/cs2/api_reference/lua/base#number) | 1144 (0x0478) | - | - | - |
| `m_flNavIgnoreUntilTime` | [number](/cs2/api_reference/lua/base#number) | 1148 (0x047C) | - | - | - |
| `m_vecAngVelocity` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 1152 (0x0480) | - | - | - |
| `m_bNetworkQuantizeOriginAndAngles` | [boolean](/cs2/api_reference/lua/base#boolean) | 1164 (0x048C) | - | - | - |
| `m_bLagCompensate` | [boolean](/cs2/api_reference/lua/base#boolean) | 1165 (0x048D) | - | - | - |
| `m_pBlocker` | [value.View](/cs2/api_reference/engine/value#valueview) | 1168 (0x0490) | - | - | - |
| `m_flLocalTime` | [number](/cs2/api_reference/lua/base#number) | 1172 (0x0494) | - | - | - |
| `m_flVPhysicsUpdateLocalTime` | [number](/cs2/api_reference/lua/base#number) | 1176 (0x0498) | - | - | - |
| `m_nBloodType` | [BloodType](/cs2/dumped_data/schema/server/BloodType) | 1180 (0x049C) | - | - | - |
| `m_pPulseGraphInstance` | [CPulseGraphInstance\_ServerEntity](/cs2/dumped_data/schema/server/CPulseGraphInstance_ServerEntity)? | 1184 (0x04A0) | - | - | `MKV3TransferSaveOpsForField`: "GetPulseInstanceSaveRestoreOps" |

## Inherited Fields From CBaseModelEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CRenderComponent` | [CRenderComponent](/cs2/dumped_data/schema/server/CRenderComponent)? | 1192 (0x04A8) | - | - | `MNotSaved` |
| `m_CHitboxComponent` | [CHitboxComponent](/cs2/dumped_data/schema/server/CHitboxComponent) | 1200 (0x04B0) | - | - | - |
| `m_pChoreoComponent` | [CChoreoComponent](/cs2/dumped_data/schema/server/CChoreoComponent)? | 1224 (0x04C8) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed0` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 1232 (0x04D0) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed1` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 1236 (0x04D4) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed2` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 1240 (0x04D8) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed3` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 1244 (0x04DC) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed4` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 1248 (0x04E0) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed0_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 1252 (0x04E4) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed1_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 1256 (0x04E8) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed2_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 1260 (0x04EC) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed3_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 1264 (0x04F0) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed4_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 1268 (0x04F4) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed0_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 1272 (0x04F8) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed1_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 1273 (0x04F9) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed2_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 1274 (0x04FA) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed3_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 1275 (0x04FB) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed4_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 1276 (0x04FC) | - | - | - |
| `m_pDestructiblePartsSystemComponent` | [CDestructiblePartsComponent](/cs2/dumped_data/schema/server/CDestructiblePartsComponent)? | 1280 (0x0500) | - | - | - |
| `m_OnDestructibleHitGroupDamageLevelChanged` | [value.View](/cs2/api_reference/engine/value#valueview) | 1288 (0x0508) | - | - | - |
| `m_flDissolveStartTime` | [number](/cs2/api_reference/lua/base#number) | 1328 (0x0530) | - | - | - |
| `m_OnIgnite` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1336 (0x0538) | - | - | - |
| `m_nRenderMode` | [RenderMode\_t](/cs2/dumped_data/schema/server/RenderMode_t) | 1360 (0x0550) | - | - | - |
| `m_nRenderFX` | [RenderFx\_t](/cs2/dumped_data/schema/server/RenderFx_t) | 1361 (0x0551) | - | - | - |
| `m_bAllowFadeInView` | [boolean](/cs2/api_reference/lua/base#boolean) | 1362 (0x0552) | - | - | - |
| `m_clrRender` | [Color](/cs2/api_reference/mathlib/color#color-1) | 1392 (0x0570) | - | - | - |
| `m_vecRenderAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[EntityRenderAttribute\_t](/cs2/dumped_data/schema/server/EntityRenderAttribute_t)&gt; | 1400 (0x0578) | - | - | - |
| `m_bRenderToCubemaps` | [boolean](/cs2/api_reference/lua/base#boolean) | 1504 (0x05E0) | - | - | - |
| `m_bExpandRenderBoundsToIncludeCloth` | [boolean](/cs2/api_reference/lua/base#boolean) | 1505 (0x05E1) | - | - | - |
| `m_bNoInterpolate` | [boolean](/cs2/api_reference/lua/base#boolean) | 1506 (0x05E2) | - | - | - |
| `m_Collision` | [CCollisionProperty](/cs2/dumped_data/schema/server/CCollisionProperty) | 1512 (0x05E8) | - | - | - |
| `m_Glow` | [CGlowProperty](/cs2/dumped_data/schema/server/CGlowProperty) | 1696 (0x06A0) | - | - | - |
| `m_flGlowBackfaceMult` | [number](/cs2/api_reference/lua/base#number) | 1784 (0x06F8) | - | - | - |
| `m_fadeMinDist` | [number](/cs2/api_reference/lua/base#number) | 1788 (0x06FC) | - | - | - |
| `m_fadeMaxDist` | [number](/cs2/api_reference/lua/base#number) | 1792 (0x0700) | - | - | - |
| `m_flFadeScale` | [number](/cs2/api_reference/lua/base#number) | 1796 (0x0704) | - | - | - |
| `m_flShadowStrength` | [number](/cs2/api_reference/lua/base#number) | 1800 (0x0708) | - | - | - |
| `m_nObjectCulling` | [number](/cs2/api_reference/lua/base#number) | 1804 (0x070C) | - | - | - |
| `m_bodyGroupTotalRequestCount` | [number](/cs2/api_reference/lua/base#number) | 1808 (0x0710) | - | - | - |
| `m_bodyGroupRequests` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CBaseModelEntity.BodyGroupRequest\_t](/cs2/dumped_data/schema/server/CBaseModelEntity::BodyGroupRequest_t)&gt; | 1816 (0x0718) | - | - | - |
| `m_bodyGroupChoices` | [value.View](/cs2/api_reference/engine/value#valueview) | 2032 (0x07F0) | - | - | - |
| `m_vecViewOffset` | [CNetworkViewOffsetVector](/cs2/dumped_data/schema/server/CNetworkViewOffsetVector) | 2072 (0x0818) | - | - | - |
| `m_bvDisabledHitGroups` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 1&gt; | 2120 (0x0848) | - | - | `MKV3TransferSaveOpsForField`: "GetHitgroupDisableListSaveRestoreOps" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_FuncMover](/cs2/dumped_data/schema/client/C_FuncMover) | class | - |
| Deadlock | server | [CFuncMover](/deadlock/dumped_data/schema/server/CFuncMover) | class | differs |

