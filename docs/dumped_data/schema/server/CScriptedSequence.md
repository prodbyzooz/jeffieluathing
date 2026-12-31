> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CScriptedSequence"
navbar: dynamic
asidebar: hide
---
# CScriptedSequence

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1776 (0x06F0)`
- Size bytes: `1776`
- Parent: `CBaseEntity`
- Inherited fields: `88`
- Product: Counter-Strike 2

## Inheritance

- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iszEntry` | [string](/cs2/api_reference/lua/base#string) | 1192 (0x04A8) | - | - | - |
| `m_iszPreIdle` | [string](/cs2/api_reference/lua/base#string) | 1200 (0x04B0) | - | - | - |
| `m_iszPlay` | [string](/cs2/api_reference/lua/base#string) | 1208 (0x04B8) | - | - | - |
| `m_iszPostIdle` | [string](/cs2/api_reference/lua/base#string) | 1216 (0x04C0) | - | - | - |
| `m_iszModifierToAddOnPlay` | [string](/cs2/api_reference/lua/base#string) | 1224 (0x04C8) | - | - | - |
| `m_iszNextScript` | [string](/cs2/api_reference/lua/base#string) | 1232 (0x04D0) | - | - | - |
| `m_iszEntity` | [string](/cs2/api_reference/lua/base#string) | 1240 (0x04D8) | - | - | - |
| `m_iszSyncGroup` | [string](/cs2/api_reference/lua/base#string) | 1248 (0x04E0) | - | - | - |
| `m_nMoveTo` | [ScriptedMoveTo\_t](/cs2/dumped_data/schema/modellib/ScriptedMoveTo_t) | 1256 (0x04E8) | - | - | - |
| `m_nMoveToGait` | [SharedMovementGait\_t](/cs2/dumped_data/schema/modellib/SharedMovementGait_t) | 1260 (0x04EC) | - | - | - |
| `m_nHeldWeaponBehavior` | [ScriptedHeldWeaponBehavior\_t](/cs2/dumped_data/schema/modellib/ScriptedHeldWeaponBehavior_t) | 1264 (0x04F0) | - | - | - |
| `m_nForcedCrouchState` | [ForcedCrouchState\_t](/cs2/dumped_data/schema/server/ForcedCrouchState_t) | 1268 (0x04F4) | - | - | - |
| `m_bIsPlayingPreIdle` | [boolean](/cs2/api_reference/lua/base#boolean) | 1272 (0x04F8) | - | - | - |
| `m_bIsPlayingEntry` | [boolean](/cs2/api_reference/lua/base#boolean) | 1273 (0x04F9) | - | - | - |
| `m_bIsPlayingAction` | [boolean](/cs2/api_reference/lua/base#boolean) | 1274 (0x04FA) | - | - | - |
| `m_bIsPlayingPostIdle` | [boolean](/cs2/api_reference/lua/base#boolean) | 1275 (0x04FB) | - | - | - |
| `m_bDontRotateOther` | [boolean](/cs2/api_reference/lua/base#boolean) | 1276 (0x04FC) | - | - | - |
| `m_bIsRepeatable` | [boolean](/cs2/api_reference/lua/base#boolean) | 1277 (0x04FD) | - | - | - |
| `m_bShouldLeaveCorpse` | [boolean](/cs2/api_reference/lua/base#boolean) | 1278 (0x04FE) | - | - | - |
| `m_bStartOnSpawn` | [boolean](/cs2/api_reference/lua/base#boolean) | 1279 (0x04FF) | - | - | - |
| `m_bDisallowInterrupts` | [boolean](/cs2/api_reference/lua/base#boolean) | 1280 (0x0500) | - | - | - |
| `m_bCanOverrideNPCState` | [boolean](/cs2/api_reference/lua/base#boolean) | 1281 (0x0501) | - | - | - |
| `m_bDontTeleportAtEnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 1282 (0x0502) | - | - | - |
| `m_bHighPriority` | [boolean](/cs2/api_reference/lua/base#boolean) | 1283 (0x0503) | - | - | - |
| `m_bHideDebugComplaints` | [boolean](/cs2/api_reference/lua/base#boolean) | 1284 (0x0504) | - | - | - |
| `m_bContinueOnDeath` | [boolean](/cs2/api_reference/lua/base#boolean) | 1285 (0x0505) | - | - | - |
| `m_bLoopPreIdleSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 1286 (0x0506) | - | - | - |
| `m_bLoopActionSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 1287 (0x0507) | - | - | - |
| `m_bLoopPostIdleSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 1288 (0x0508) | - | - | - |
| `m_bSynchPostIdles` | [boolean](/cs2/api_reference/lua/base#boolean) | 1289 (0x0509) | - | - | - |
| `m_bIgnoreLookAt` | [boolean](/cs2/api_reference/lua/base#boolean) | 1290 (0x050A) | - | - | - |
| `m_bIgnoreGravity` | [boolean](/cs2/api_reference/lua/base#boolean) | 1291 (0x050B) | - | - | - |
| `m_bDisableNPCCollisions` | [boolean](/cs2/api_reference/lua/base#boolean) | 1292 (0x050C) | - | - | - |
| `m_bKeepAnimgraphLockedPost` | [boolean](/cs2/api_reference/lua/base#boolean) | 1293 (0x050D) | - | - | - |
| `m_bDontAddModifiers` | [boolean](/cs2/api_reference/lua/base#boolean) | 1294 (0x050E) | - | - | - |
| `m_bDisableAimingWhileMoving` | [boolean](/cs2/api_reference/lua/base#boolean) | 1295 (0x050F) | - | - | - |
| `m_bIgnoreRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 1296 (0x0510) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 1300 (0x0514) | - | - | - |
| `m_flRepeat` | [number](/cs2/api_reference/lua/base#number) | 1304 (0x0518) | - | - | - |
| `m_flPlayAnimFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 1308 (0x051C) | - | - | - |
| `m_flMoveInterpTime` | [number](/cs2/api_reference/lua/base#number) | 1312 (0x0520) | - | - | - |
| `m_flAngRate` | [number](/cs2/api_reference/lua/base#number) | 1316 (0x0524) | - | - | - |
| `m_flMoveSpeed` | [number](/cs2/api_reference/lua/base#number) | 1320 (0x0528) | - | - | - |
| `m_bWaitUntilMoveCompletesToStartAnimation` | [boolean](/cs2/api_reference/lua/base#boolean) | 1324 (0x052C) | - | - | - |
| `m_nNotReadySequenceCount` | [number](/cs2/api_reference/lua/base#number) | 1328 (0x0530) | - | - | - |
| `m_startTime` | [number](/cs2/api_reference/lua/base#number) | 1332 (0x0534) | - | - | - |
| `m_bWaitForBeginSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 1336 (0x0538) | - | - | - |
| `m_saved_effects` | [number](/cs2/api_reference/lua/base#number) | 1340 (0x053C) | - | - | - |
| `m_savedFlags` | [number](/cs2/api_reference/lua/base#number) | 1344 (0x0540) | - | - | - |
| `m_savedCollisionGroup` | [number](/cs2/api_reference/lua/base#number) | 1348 (0x0544) | - | - | - |
| `m_bInterruptable` | [boolean](/cs2/api_reference/lua/base#boolean) | 1352 (0x0548) | - | - | - |
| `m_sequenceStarted` | [boolean](/cs2/api_reference/lua/base#boolean) | 1353 (0x0549) | - | - | - |
| `m_bPositionRelativeToOtherEntity` | [boolean](/cs2/api_reference/lua/base#boolean) | 1354 (0x054A) | - | - | - |
| `m_hTargetEnt` | [value.View](/cs2/api_reference/engine/value#valueview) | 1356 (0x054C) | - | - | - |
| `m_hNextCine` | [value.View](/cs2/api_reference/engine/value#valueview) | 1360 (0x0550) | - | - | - |
| `m_bThinking` | [boolean](/cs2/api_reference/lua/base#boolean) | 1364 (0x0554) | - | - | - |
| `m_bInitiatedSelfDelete` | [boolean](/cs2/api_reference/lua/base#boolean) | 1365 (0x0555) | - | - | - |
| `m_bIsTeleportingDueToMoveTo` | [boolean](/cs2/api_reference/lua/base#boolean) | 1366 (0x0556) | - | - | - |
| `m_bAllowCustomInterruptConditions` | [boolean](/cs2/api_reference/lua/base#boolean) | 1367 (0x0557) | - | - | - |
| `m_hForcedTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 1368 (0x0558) | - | - | - |
| `m_bDontCancelOtherSequences` | [boolean](/cs2/api_reference/lua/base#boolean) | 1372 (0x055C) | - | - | - |
| `m_bForceSynch` | [boolean](/cs2/api_reference/lua/base#boolean) | 1373 (0x055D) | - | - | - |
| `m_bPreventUpdateYawOnFinish` | [boolean](/cs2/api_reference/lua/base#boolean) | 1374 (0x055E) | - | - | - |
| `m_bEnsureOnNavmeshOnFinish` | [boolean](/cs2/api_reference/lua/base#boolean) | 1375 (0x055F) | - | - | - |
| `m_onDeathBehavior` | [ScriptedOnDeath\_t](/cs2/dumped_data/schema/server/ScriptedOnDeath_t) | 1376 (0x0560) | - | - | - |
| `m_ConflictResponse` | [ScriptedConflictResponse\_t](/cs2/dumped_data/schema/server/ScriptedConflictResponse_t) | 1380 (0x0564) | - | - | - |
| `m_OnBeginSequence` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1384 (0x0568) | - | - | - |
| `m_OnActionStartOrLoop` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1408 (0x0580) | - | - | - |
| `m_OnEndSequence` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1432 (0x0598) | - | - | - |
| `m_OnPostIdleEndSequence` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1456 (0x05B0) | - | - | - |
| `m_OnCancelSequence` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1480 (0x05C8) | - | - | - |
| `m_OnCancelFailedSequence` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1504 (0x05E0) | - | - | - |
| `m_OnScriptEvent` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput), 8&gt; | 1528 (0x05F8) | - | - | - |
| `m_matOtherToMain` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 1728 (0x06C0) | - | - | - |
| `m_hInteractionMainEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 1760 (0x06E0) | - | - | - |
| `m_iPlayerDeathBehavior` | [number](/cs2/api_reference/lua/base#number) | 1764 (0x06E4) | - | - | - |
| `m_bSkipFadeIn` | [boolean](/cs2/api_reference/lua/base#boolean) | 1768 (0x06E8) | - | - | - |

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

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CScriptedSequence](/deadlock/dumped_data/schema/server/CScriptedSequence) | class | differs |

