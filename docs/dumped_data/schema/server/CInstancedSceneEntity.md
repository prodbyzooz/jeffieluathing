> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CInstancedSceneEntity"
navbar: dynamic
asidebar: hide
---
# CInstancedSceneEntity

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `2072 (0x0818)`
- Size bytes: `2072`
- Parent: `CSceneEntity`
- Inherited fields: `160`
- Product: Counter-Strike 2

## Inheritance

- [CSceneEntity](/cs2/dumped_data/schema/server/CSceneEntity) (class)
- [CPointEntity](/cs2/dumped_data/schema/server/CPointEntity) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 2048 (0x0800) | - | - | - |
| `m_bHadOwner` | [boolean](/cs2/api_reference/lua/base#boolean) | 2052 (0x0804) | - | - | - |
| `m_flPostSpeakDelay` | [number](/cs2/api_reference/lua/base#number) | 2056 (0x0808) | - | - | - |
| `m_flPreDelay` | [number](/cs2/api_reference/lua/base#number) | 2060 (0x080C) | - | - | - |
| `m_bIsBackground` | [boolean](/cs2/api_reference/lua/base#boolean) | 2064 (0x0810) | - | - | - |
| `m_hTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 2068 (0x0814) | - | - | - |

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

## Inherited Fields From CPointEntity

No fields.

## Inherited Fields From CSceneEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iszSceneFile` | [string](/cs2/api_reference/lua/base#string) | 1200 (0x04B0) | - | - | - |
| `m_iszTarget1` | [string](/cs2/api_reference/lua/base#string) | 1208 (0x04B8) | - | - | - |
| `m_iszTarget2` | [string](/cs2/api_reference/lua/base#string) | 1216 (0x04C0) | - | - | - |
| `m_iszTarget3` | [string](/cs2/api_reference/lua/base#string) | 1224 (0x04C8) | - | - | - |
| `m_iszTarget4` | [string](/cs2/api_reference/lua/base#string) | 1232 (0x04D0) | - | - | - |
| `m_iszTarget5` | [string](/cs2/api_reference/lua/base#string) | 1240 (0x04D8) | - | - | - |
| `m_iszTarget6` | [string](/cs2/api_reference/lua/base#string) | 1248 (0x04E0) | - | - | - |
| `m_iszTarget7` | [string](/cs2/api_reference/lua/base#string) | 1256 (0x04E8) | - | - | - |
| `m_iszTarget8` | [string](/cs2/api_reference/lua/base#string) | 1264 (0x04F0) | - | - | - |
| `m_hTarget1` | [value.View](/cs2/api_reference/engine/value#valueview) | 1272 (0x04F8) | - | - | - |
| `m_hTarget2` | [value.View](/cs2/api_reference/engine/value#valueview) | 1276 (0x04FC) | - | - | - |
| `m_hTarget3` | [value.View](/cs2/api_reference/engine/value#valueview) | 1280 (0x0500) | - | - | - |
| `m_hTarget4` | [value.View](/cs2/api_reference/engine/value#valueview) | 1284 (0x0504) | - | - | - |
| `m_hTarget5` | [value.View](/cs2/api_reference/engine/value#valueview) | 1288 (0x0508) | - | - | - |
| `m_hTarget6` | [value.View](/cs2/api_reference/engine/value#valueview) | 1292 (0x050C) | - | - | - |
| `m_hTarget7` | [value.View](/cs2/api_reference/engine/value#valueview) | 1296 (0x0510) | - | - | - |
| `m_hTarget8` | [value.View](/cs2/api_reference/engine/value#valueview) | 1300 (0x0514) | - | - | - |
| `m_hLocatorOrigin` | [value.View](/cs2/api_reference/engine/value#valueview) | 1304 (0x0518) | - | - | - |
| `m_sTargetAttachment` | [string](/cs2/api_reference/lua/base#string) | 1312 (0x0520) | - | - | - |
| `m_bIsPlayingBack` | [boolean](/cs2/api_reference/lua/base#boolean) | 1320 (0x0528) | - | - | - |
| `m_bPaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 1321 (0x0529) | - | - | - |
| `m_bMultiplayer` | [boolean](/cs2/api_reference/lua/base#boolean) | 1322 (0x052A) | - | - | - |
| `m_bAutogenerated` | [boolean](/cs2/api_reference/lua/base#boolean) | 1323 (0x052B) | - | - | - |
| `m_flForceClientTime` | [number](/cs2/api_reference/lua/base#number) | 1324 (0x052C) | - | - | - |
| `m_flCurrentTime` | [number](/cs2/api_reference/lua/base#number) | 1328 (0x0530) | - | - | - |
| `m_flFrameTime` | [number](/cs2/api_reference/lua/base#number) | 1332 (0x0534) | - | - | - |
| `m_bCancelAtNextInterrupt` | [boolean](/cs2/api_reference/lua/base#boolean) | 1336 (0x0538) | - | - | - |
| `m_bRemoveOnCompletion` | [boolean](/cs2/api_reference/lua/base#boolean) | 1337 (0x0539) | - | - | - |
| `m_fPitch` | [number](/cs2/api_reference/lua/base#number) | 1340 (0x053C) | - | - | - |
| `m_bAutomated` | [boolean](/cs2/api_reference/lua/base#boolean) | 1344 (0x0540) | - | - | - |
| `m_nAutomatedAction` | [number](/cs2/api_reference/lua/base#number) | 1348 (0x0544) | - | - | - |
| `m_flAutomationDelay` | [number](/cs2/api_reference/lua/base#number) | 1352 (0x0548) | - | - | - |
| `m_flAutomationTime` | [number](/cs2/api_reference/lua/base#number) | 1356 (0x054C) | - | - | - |
| `m_nSpeechPriority` | [number](/cs2/api_reference/lua/base#number) | 1360 (0x0550) | - | - | - |
| `m_bPausedViaInput` | [boolean](/cs2/api_reference/lua/base#boolean) | 1364 (0x0554) | - | - | - |
| `m_bPauseAtNextInterrupt` | [boolean](/cs2/api_reference/lua/base#boolean) | 1365 (0x0555) | - | - | - |
| `m_bWaitingForActor` | [boolean](/cs2/api_reference/lua/base#boolean) | 1366 (0x0556) | - | - | - |
| `m_bWaitingForInterrupt` | [boolean](/cs2/api_reference/lua/base#boolean) | 1367 (0x0557) | - | - | - |
| `m_bInterruptedActorsScenes` | [boolean](/cs2/api_reference/lua/base#boolean) | 1368 (0x0558) | - | - | - |
| `m_bBreakOnNonIdle` | [boolean](/cs2/api_reference/lua/base#boolean) | 1369 (0x0559) | - | - | - |
| `m_bSceneFinished` | [boolean](/cs2/api_reference/lua/base#boolean) | 1370 (0x055A) | - | - | - |
| `m_hActorList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 1376 (0x0560) | - | - | - |
| `m_hRemoveActorList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 1400 (0x0578) | - | - | - |
| `m_nSceneStringIndex` | [number](/cs2/api_reference/lua/base#number) | 1472 (0x05C0) | - | - | `MNotSaved` |
| `m_OnStart` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1480 (0x05C8) | - | - | - |
| `m_OnCompletion` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1504 (0x05E0) | - | - | - |
| `m_OnCanceled` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1528 (0x05F8) | - | - | - |
| `m_OnPaused` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1552 (0x0610) | - | - | - |
| `m_OnResumed` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1576 (0x0628) | - | - | - |
| `m_OnPulseRequirement` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1600 (0x0640) | - | - | - |
| `m_TargetNameMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 1744 (0x06D0) | - | - | - |
| `m_AnchorNameMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 1784 (0x06F8) | - | - | - |
| `m_ActorGraphMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 1824 (0x0720) | - | - | - |
| `m_ActorClipMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 1864 (0x0748) | - | - | - |
| `m_ActorMap` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ActorMapping\_t](/cs2/dumped_data/schema/server/ActorMapping_t)&gt; | 1904 (0x0770) | - | - | - |
| `m_hInterruptScene` | [value.View](/cs2/api_reference/engine/value#valueview) | 1928 (0x0788) | - | - | - |
| `m_nInterruptCount` | [number](/cs2/api_reference/lua/base#number) | 1932 (0x078C) | - | - | - |
| `m_responseConcept` | [string](/cs2/api_reference/lua/base#string) | 1936 (0x0790) | - | - | - |
| `m_responseCriteria` | [string](/cs2/api_reference/lua/base#string) | 1944 (0x0798) | - | - | - |
| `m_bSceneMissing` | [boolean](/cs2/api_reference/lua/base#boolean) | 1952 (0x07A0) | - | - | `MNotSaved` |
| `m_bInterrupted` | [boolean](/cs2/api_reference/lua/base#boolean) | 1953 (0x07A1) | - | - | - |
| `m_bCompletedEarly` | [boolean](/cs2/api_reference/lua/base#boolean) | 1954 (0x07A2) | - | - | - |
| `m_bInterruptSceneFinished` | [boolean](/cs2/api_reference/lua/base#boolean) | 1955 (0x07A3) | - | - | - |
| `m_bRestoring` | [boolean](/cs2/api_reference/lua/base#boolean) | 1956 (0x07A4) | - | - | `MNotSaved` |
| `m_hNotifySceneCompletion` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 1960 (0x07A8) | - | - | - |
| `m_hListManagers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 1984 (0x07C0) | - | - | - |
| `m_iszSoundName` | [string](/cs2/api_reference/lua/base#string) | 2008 (0x07D8) | - | - | - |
| `m_iszSequenceName` | [string](/cs2/api_reference/lua/base#string) | 2016 (0x07E0) | - | - | - |
| `m_hActor` | [value.View](/cs2/api_reference/engine/value#valueview) | 2024 (0x07E8) | - | - | - |
| `m_hActivator` | [value.View](/cs2/api_reference/engine/value#valueview) | 2028 (0x07EC) | - | - | - |
| `m_BusyActor` | [number](/cs2/api_reference/lua/base#number) | 2032 (0x07F0) | - | - | - |
| `m_iPlayerDeathBehavior` | [SceneOnPlayerDeath\_t](/cs2/dumped_data/schema/server/SceneOnPlayerDeath_t) | 2036 (0x07F4) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CInstancedSceneEntity](/deadlock/dumped_data/schema/server/CInstancedSceneEntity) | class | differs |

