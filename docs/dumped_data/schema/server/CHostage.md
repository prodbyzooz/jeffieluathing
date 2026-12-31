> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CHostage"
navbar: dynamic
asidebar: hide
---
# CHostage

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `11680 (0x2DA0)`
- Size bytes: `11680`
- Parent: `CHostageExpresserShim`
- Inherited fields: `158`
- Product: Counter-Strike 2

## Inheritance

- [CHostageExpresserShim](/cs2/dumped_data/schema/server/CHostageExpresserShim) (class)
- [CBaseCombatCharacter](/cs2/dumped_data/schema/server/CBaseCombatCharacter) (class)
- [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) (class)
- [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OnHostageBeginGrab` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2872 (0x0B38) | - | - | - |
| `m_OnFirstPickedUp` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2896 (0x0B50) | - | - | - |
| `m_OnDroppedNotRescued` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2920 (0x0B68) | - | - | - |
| `m_OnRescued` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2944 (0x0B80) | - | - | - |
| `m_entitySpottedState` | [EntitySpottedState\_t](/cs2/dumped_data/schema/server/EntitySpottedState_t) | 2968 (0x0B98) | - | - | - |
| `m_nSpotRules` | [number](/cs2/api_reference/lua/base#number) | 2992 (0x0BB0) | - | - | - |
| `m_uiHostageSpawnExclusionGroupMask` | [number](/cs2/api_reference/lua/base#number) | 2996 (0x0BB4) | - | - | - |
| `m_nHostageSpawnRandomFactor` | [number](/cs2/api_reference/lua/base#number) | 3000 (0x0BB8) | - | - | - |
| `m_bRemove` | [boolean](/cs2/api_reference/lua/base#boolean) | 3004 (0x0BBC) | - | - | - |
| `m_vel` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3008 (0x0BC0) | - | - | - |
| `m_isRescued` | [boolean](/cs2/api_reference/lua/base#boolean) | 3020 (0x0BCC) | - | - | - |
| `m_jumpedThisFrame` | [boolean](/cs2/api_reference/lua/base#boolean) | 3021 (0x0BCD) | - | - | - |
| `m_nHostageState` | [number](/cs2/api_reference/lua/base#number) | 3024 (0x0BD0) | - | - | - |
| `m_leader` | [value.View](/cs2/api_reference/engine/value#valueview) | 3028 (0x0BD4) | - | - | - |
| `m_lastLeader` | [value.View](/cs2/api_reference/engine/value#valueview) | 3032 (0x0BD8) | - | - | - |
| `m_reuseTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 3040 (0x0BE0) | - | - | - |
| `m_hasBeenUsed` | [boolean](/cs2/api_reference/lua/base#boolean) | 3064 (0x0BF8) | - | - | - |
| `m_accel` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3068 (0x0BFC) | - | - | - |
| `m_isRunning` | [boolean](/cs2/api_reference/lua/base#boolean) | 3080 (0x0C08) | - | - | - |
| `m_isCrouching` | [boolean](/cs2/api_reference/lua/base#boolean) | 3081 (0x0C09) | - | - | - |
| `m_jumpTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 3088 (0x0C10) | - | - | - |
| `m_isWaitingForLeader` | [boolean](/cs2/api_reference/lua/base#boolean) | 3112 (0x0C28) | - | - | - |
| `m_repathTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 11320 (0x2C38) | - | - | - |
| `m_inhibitDoorTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 11344 (0x2C50) | - | - | - |
| `m_inhibitObstacleAvoidanceTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 11488 (0x2CE0) | - | - | - |
| `m_wiggleTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 11520 (0x2D00) | - | - | - |
| `m_isAdjusted` | [boolean](/cs2/api_reference/lua/base#boolean) | 11548 (0x2D1C) | - | - | - |
| `m_bHandsHaveBeenCut` | [boolean](/cs2/api_reference/lua/base#boolean) | 11549 (0x2D1D) | - | - | - |
| `m_hHostageGrabber` | [value.View](/cs2/api_reference/engine/value#valueview) | 11552 (0x2D20) | - | - | - |
| `m_fLastGrabTime` | [number](/cs2/api_reference/lua/base#number) | 11556 (0x2D24) | - | - | - |
| `m_flGrabStartTime` | [number](/cs2/api_reference/lua/base#number) | 11560 (0x2D28) | - | - | - |
| `m_vecPositionWhenStartedDroppingToGround` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 11564 (0x2D2C) | - | - | - |
| `m_vecGrabbedPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 11576 (0x2D38) | - | - | - |
| `m_flRescueStartTime` | [number](/cs2/api_reference/lua/base#number) | 11588 (0x2D44) | - | - | - |
| `m_flGrabSuccessTime` | [number](/cs2/api_reference/lua/base#number) | 11592 (0x2D48) | - | - | - |
| `m_flDropStartTime` | [number](/cs2/api_reference/lua/base#number) | 11596 (0x2D4C) | - | - | - |
| `m_nApproachRewardPayouts` | [number](/cs2/api_reference/lua/base#number) | 11600 (0x2D50) | - | - | - |
| `m_nPickupEventCount` | [number](/cs2/api_reference/lua/base#number) | 11604 (0x2D54) | - | - | - |
| `m_vecSpawnGroundPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 11608 (0x2D58) | - | - | - |
| `m_vecHostageResetPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 11664 (0x2D90) | - | - | - |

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

## Inherited Fields From CBaseAnimGraph

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_graphControllerManager` | [CAnimGraphControllerManager](/cs2/dumped_data/schema/server/CAnimGraphControllerManager) | 2128 (0x0850) | - | - | - |
| `m_pMainGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 2280 (0x08E8) | - | - | - |
| `m_bInitiallyPopulateInterpHistory` | [boolean](/cs2/api_reference/lua/base#boolean) | 2288 (0x08F0) | - | - | - |
| `m_OnLayerCycleUpdated` | [value.View](/cs2/api_reference/engine/value#valueview) | 2296 (0x08F8) | - | - | - |
| `m_OnExternalChoreoGraphChanged` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2328 (0x0918) | - | - | - |
| `m_pChoreoServices` | [IChoreoServices](/cs2/dumped_data/schema/server/IChoreoServices)? | 2352 (0x0930) | - | - | `MKV3TransferSaveOpsForField`: "GetChoreoServicesSaveRestoreOps" |
| `m_bAnimGraphUpdateEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 2360 (0x0938) | - | - | - |
| `m_bAnimationUpdateScheduled` | [boolean](/cs2/api_reference/lua/base#boolean) | 2361 (0x0939) | - | - | `MNotSaved` |
| `m_vecForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2364 (0x093C) | - | - | `MNotSaved` |
| `m_nForceBone` | [number](/cs2/api_reference/lua/base#number) | 2376 (0x0948) | - | - | `MNotSaved` |
| `m_pRagdollControl` | [IPhysicsRagdollControl](/cs2/dumped_data/schema/vphysics2/IPhysicsRagdollControl)? | 2392 (0x0958) | - | - | `MPhysPtr` |
| `m_RagdollPose` | [PhysicsRagdollPose\_t](/cs2/dumped_data/schema/server/PhysicsRagdollPose_t) | 2400 (0x0960) | - | - | - |
| `m_bRagdollEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 2440 (0x0988) | - | - | - |
| `m_bRagdollClientSide` | [boolean](/cs2/api_reference/lua/base#boolean) | 2441 (0x0989) | - | - | `MNotSaved` |
| `m_bShouldUpdateTransformations` | [boolean](/cs2/api_reference/lua/base#boolean) | 2442 (0x098A) | - | - | - |
| `m_xParentedRagdollRootInEntitySpace` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 2448 (0x0990) | - | - | - |

## Inherited Fields From CBaseCombatCharacter

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bForceServerRagdoll` | [boolean](/cs2/api_reference/lua/base#boolean) | 2624 (0x0A40) | - | - | - |
| `m_hMyWearables` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 2632 (0x0A48) | - | - | `MNotSaved` |
| `m_impactEnergyScale` | [number](/cs2/api_reference/lua/base#number) | 2656 (0x0A60) | - | - | - |
| `m_bApplyStressDamage` | [boolean](/cs2/api_reference/lua/base#boolean) | 2660 (0x0A64) | - | - | - |
| `m_bDeathEventsDispatched` | [boolean](/cs2/api_reference/lua/base#boolean) | 2661 (0x0A65) | - | - | - |
| `m_vecRelationships` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RelationshipOverride\_t](/cs2/dumped_data/schema/server/RelationshipOverride_t)&gt; | 2728 (0x0AA8) | - | - | - |
| `m_strRelationships` | [string](/cs2/api_reference/lua/base#string) | 2752 (0x0AC0) | - | - | - |
| `m_eHull` | [Hull\_t](/cs2/dumped_data/schema/server/Hull_t) | 2760 (0x0AC8) | - | - | - |
| `m_nNavHullIdx` | [number](/cs2/api_reference/lua/base#number) | 2764 (0x0ACC) | - | - | - |
| `m_movementStats` | [CMovementStatsProperty](/cs2/dumped_data/schema/server/CMovementStatsProperty) | 2768 (0x0AD0) | - | - | - |

## Inherited Fields From CHostageExpresserShim

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pExpresser` | [CAI\_Expresser](/cs2/dumped_data/schema/server/CAI_Expresser)? | 2832 (0x0B10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CHostageAlias\_info\_hostage\_spawn](/cs2/dumped_data/schema/server/CHostageAlias_info_hostage_spawn) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_Hostage](/cs2/dumped_data/schema/client/C_Hostage) | class | - |

