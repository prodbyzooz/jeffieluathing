> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `2432 (0x0980)`
- Size bytes: `2432`
- Parent: `CBasePlayerController`
- Inherited fields: `102`
- Product: Counter-Strike 2

## Inheritance

- [CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController) (class)
- [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pInGameMoneyServices` | [CCSPlayerController\_InGameMoneyServices](/cs2/dumped_data/schema/client/CCSPlayerController_InGameMoneyServices)? | 2072 (0x0818) | - | - | - |
| `m_pInventoryServices` | [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/client/CCSPlayerController_InventoryServices)? | 2080 (0x0820) | - | - | - |
| `m_pActionTrackingServices` | [CCSPlayerController\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayerController_ActionTrackingServices)? | 2088 (0x0828) | - | - | - |
| `m_pDamageServices` | [CCSPlayerController\_DamageServices](/cs2/dumped_data/schema/client/CCSPlayerController_DamageServices)? | 2096 (0x0830) | - | - | - |
| `m_iPing` | [number](/cs2/api_reference/lua/base#number) | 2104 (0x0838) | - | - | - |
| `m_bHasCommunicationAbuseMute` | [boolean](/cs2/api_reference/lua/base#boolean) | 2108 (0x083C) | - | - | - |
| `m_uiCommunicationMuteFlags` | [number](/cs2/api_reference/lua/base#number) | 2112 (0x0840) | - | - | - |
| `m_szCrosshairCodes` | [string](/cs2/api_reference/lua/base#string) | 2120 (0x0848) | - | - | - |
| `m_iPendingTeamNum` | [number](/cs2/api_reference/lua/base#number) | 2128 (0x0850) | - | - | - |
| `m_flForceTeamTime` | [number](/cs2/api_reference/lua/base#number) | 2132 (0x0854) | - | - | - |
| `m_iCompTeammateColor` | [number](/cs2/api_reference/lua/base#number) | 2136 (0x0858) | - | - | - |
| `m_bEverPlayedOnTeam` | [boolean](/cs2/api_reference/lua/base#boolean) | 2140 (0x085C) | - | - | - |
| `m_flPreviousForceJoinTeamTime` | [number](/cs2/api_reference/lua/base#number) | 2144 (0x0860) | - | - | - |
| `m_szClan` | [string](/cs2/api_reference/lua/base#string) | 2152 (0x0868) | - | - | - |
| `m_unClanId32bit` | [number](/cs2/api_reference/lua/base#number) | 2160 (0x0870) | - | - | - |
| `m_sSanitizedPlayerName` | [string](/cs2/api_reference/lua/base#string) | 2168 (0x0878) | - | - | - |
| `m_sSanitizedClanTag` | [string](/cs2/api_reference/lua/base#string) | 2176 (0x0880) | - | - | - |
| `m_iCoachingTeam` | [number](/cs2/api_reference/lua/base#number) | 2184 (0x0888) | - | - | - |
| `m_nPlayerDominated` | [integer](/cs2/api_reference/lua/base#integer) | 2192 (0x0890) | - | - | - |
| `m_nPlayerDominatingMe` | [integer](/cs2/api_reference/lua/base#integer) | 2200 (0x0898) | - | - | - |
| `m_iCompetitiveRanking` | [number](/cs2/api_reference/lua/base#number) | 2208 (0x08A0) | - | - | - |
| `m_iCompetitiveWins` | [number](/cs2/api_reference/lua/base#number) | 2212 (0x08A4) | - | - | - |
| `m_iCompetitiveRankType` | [number](/cs2/api_reference/lua/base#number) | 2216 (0x08A8) | - | - | - |
| `m_iCompetitiveRankingPredicted_Win` | [number](/cs2/api_reference/lua/base#number) | 2220 (0x08AC) | - | - | - |
| `m_iCompetitiveRankingPredicted_Loss` | [number](/cs2/api_reference/lua/base#number) | 2224 (0x08B0) | - | - | - |
| `m_iCompetitiveRankingPredicted_Tie` | [number](/cs2/api_reference/lua/base#number) | 2228 (0x08B4) | - | - | - |
| `m_nEndMatchNextMapVote` | [number](/cs2/api_reference/lua/base#number) | 2232 (0x08B8) | - | - | - |
| `m_unActiveQuestId` | [number](/cs2/api_reference/lua/base#number) | 2236 (0x08BC) | - | - | - |
| `m_rtActiveMissionPeriod` | [number](/cs2/api_reference/lua/base#number) | 2240 (0x08C0) | - | - | - |
| `m_nQuestProgressReason` | [QuestProgress.Reason](/cs2/dumped_data/schema/server/QuestProgress::Reason) | 2244 (0x08C4) | - | - | - |
| `m_unPlayerTvControlFlags` | [number](/cs2/api_reference/lua/base#number) | 2248 (0x08C8) | - | - | - |
| `m_iDraftIndex` | [number](/cs2/api_reference/lua/base#number) | 2296 (0x08F8) | - | - | - |
| `m_msQueuedModeDisconnectionTimestamp` | [number](/cs2/api_reference/lua/base#number) | 2300 (0x08FC) | - | - | - |
| `m_uiAbandonRecordedReason` | [number](/cs2/api_reference/lua/base#number) | 2304 (0x0900) | - | - | - |
| `m_eNetworkDisconnectionReason` | [number](/cs2/api_reference/lua/base#number) | 2308 (0x0904) | - | - | - |
| `m_bCannotBeKicked` | [boolean](/cs2/api_reference/lua/base#boolean) | 2312 (0x0908) | - | - | - |
| `m_bEverFullyConnected` | [boolean](/cs2/api_reference/lua/base#boolean) | 2313 (0x0909) | - | - | - |
| `m_bAbandonAllowsSurrender` | [boolean](/cs2/api_reference/lua/base#boolean) | 2314 (0x090A) | - | - | - |
| `m_bAbandonOffersInstantSurrender` | [boolean](/cs2/api_reference/lua/base#boolean) | 2315 (0x090B) | - | - | - |
| `m_bDisconnection1MinWarningPrinted` | [boolean](/cs2/api_reference/lua/base#boolean) | 2316 (0x090C) | - | - | - |
| `m_bScoreReported` | [boolean](/cs2/api_reference/lua/base#boolean) | 2317 (0x090D) | - | - | - |
| `m_nDisconnectionTick` | [number](/cs2/api_reference/lua/base#number) | 2320 (0x0910) | - | - | - |
| `m_bControllingBot` | [boolean](/cs2/api_reference/lua/base#boolean) | 2336 (0x0920) | - | - | - |
| `m_bHasControlledBotThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 2337 (0x0921) | - | - | - |
| `m_bHasBeenControlledByPlayerThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 2338 (0x0922) | - | - | - |
| `m_nBotsControlledThisRound` | [number](/cs2/api_reference/lua/base#number) | 2340 (0x0924) | - | - | - |
| `m_bCanControlObservedBot` | [boolean](/cs2/api_reference/lua/base#boolean) | 2344 (0x0928) | - | - | - |
| `m_hPlayerPawn` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 2348 (0x092C) | - | - | - |
| `m_hObserverPawn` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 2352 (0x0930) | - | - | - |
| `m_bPawnIsAlive` | [boolean](/cs2/api_reference/lua/base#boolean) | 2356 (0x0934) | - | - | - |
| `m_iPawnHealth` | [number](/cs2/api_reference/lua/base#number) | 2360 (0x0938) | - | - | - |
| `m_iPawnArmor` | [number](/cs2/api_reference/lua/base#number) | 2364 (0x093C) | - | - | - |
| `m_bPawnHasDefuser` | [boolean](/cs2/api_reference/lua/base#boolean) | 2368 (0x0940) | - | - | - |
| `m_bPawnHasHelmet` | [boolean](/cs2/api_reference/lua/base#boolean) | 2369 (0x0941) | - | - | - |
| `m_nPawnCharacterDefIndex` | [number](/cs2/api_reference/lua/base#number) | 2370 (0x0942) | - | - | - |
| `m_iPawnLifetimeStart` | [number](/cs2/api_reference/lua/base#number) | 2372 (0x0944) | - | - | - |
| `m_iPawnLifetimeEnd` | [number](/cs2/api_reference/lua/base#number) | 2376 (0x0948) | - | - | - |
| `m_iPawnBotDifficulty` | [number](/cs2/api_reference/lua/base#number) | 2380 (0x094C) | - | - | - |
| `m_hOriginalControllerOfCurrentPawn` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 2384 (0x0950) | - | - | - |
| `m_iScore` | [number](/cs2/api_reference/lua/base#number) | 2388 (0x0954) | - | - | - |
| `m_recentKillQueue` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 8&gt; | 2392 (0x0958) | - | - | - |
| `m_nFirstKill` | [number](/cs2/api_reference/lua/base#number) | 2400 (0x0960) | - | - | - |
| `m_nKillCount` | [number](/cs2/api_reference/lua/base#number) | 2401 (0x0961) | - | - | - |
| `m_bMvpNoMusic` | [boolean](/cs2/api_reference/lua/base#boolean) | 2402 (0x0962) | - | - | - |
| `m_eMvpReason` | [number](/cs2/api_reference/lua/base#number) | 2404 (0x0964) | - | - | - |
| `m_iMusicKitID` | [number](/cs2/api_reference/lua/base#number) | 2408 (0x0968) | - | - | - |
| `m_iMusicKitMVPs` | [number](/cs2/api_reference/lua/base#number) | 2412 (0x096C) | - | - | - |
| `m_iMVPs` | [number](/cs2/api_reference/lua/base#number) | 2416 (0x0970) | - | - | - |
| `m_bIsPlayerNameDirty` | [boolean](/cs2/api_reference/lua/base#boolean) | 2420 (0x0974) | - | - | - |
| `m_bFireBulletsSeedSynchronized` | [boolean](/cs2/api_reference/lua/base#boolean) | 2428 (0x097C) | - | - | - |

## Inherited Fields From CEntityInstance

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iszPrivateVScripts` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_pEntity` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 16 (0x10) | - | - | - |
| `m_CScriptComponent` | [CScriptComponent](/cs2/dumped_data/schema/entity2/CScriptComponent)? | 40 (0x28) | - | - | - |

## Inherited Fields From C\_BaseEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CBodyComponent` | [CBodyComponent](/cs2/dumped_data/schema/client/CBodyComponent)? | 48 (0x30) | - | - | - |
| `m_NetworkTransmitComponent` | [CNetworkTransmitComponent](/cs2/dumped_data/schema/server/CNetworkTransmitComponent) | 56 (0x38) | - | - | `MNotSaved` |
| `m_nLastThinkTick` | [number](/cs2/api_reference/lua/base#number) | 808 (0x0328) | - | - | `MNotSaved` |
| `m_pGameSceneNode` | [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode)? | 816 (0x0330) | - | - | `MNotSaved` |
| `m_pRenderComponent` | [CRenderComponent](/cs2/dumped_data/schema/client/CRenderComponent)? | 824 (0x0338) | - | - | `MNotSaved` |
| `m_pCollision` | [CCollisionProperty](/cs2/dumped_data/schema/client/CCollisionProperty)? | 832 (0x0340) | - | - | `MNotSaved` |
| `m_iMaxHealth` | [number](/cs2/api_reference/lua/base#number) | 840 (0x0348) | - | - | `MNotSaved` |
| `m_iHealth` | [number](/cs2/api_reference/lua/base#number) | 844 (0x034C) | - | - | - |
| `m_flDamageAccumulator` | [number](/cs2/api_reference/lua/base#number) | 848 (0x0350) | - | - | `MNotSaved` |
| `m_lifeState` | [number](/cs2/api_reference/lua/base#number) | 852 (0x0354) | - | - | `MNotSaved` |
| `m_bTakesDamage` | [boolean](/cs2/api_reference/lua/base#boolean) | 853 (0x0355) | - | - | `MNotSaved` |
| `m_nTakeDamageFlags` | [TakeDamageFlags\_t](/cs2/dumped_data/schema/server/TakeDamageFlags_t) | 856 (0x0358) | - | - | `MNotSaved` |
| `m_nPlatformType` | [EntityPlatformTypes\_t](/cs2/dumped_data/schema/server/EntityPlatformTypes_t) | 864 (0x0360) | - | - | - |
| `m_ubInterpolationFrame` | [number](/cs2/api_reference/lua/base#number) | 865 (0x0361) | - | - | `MNotSaved` |
| `m_hSceneObjectController` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 868 (0x0364) | - | - | - |
| `m_nNoInterpolationTick` | [number](/cs2/api_reference/lua/base#number) | 872 (0x0368) | - | - | `MNotSaved` |
| `m_nVisibilityNoInterpolationTick` | [number](/cs2/api_reference/lua/base#number) | 876 (0x036C) | - | - | `MNotSaved` |
| `m_flProxyRandomValue` | [number](/cs2/api_reference/lua/base#number) | 880 (0x0370) | - | - | `MNotSaved` |
| `m_iEFlags` | [number](/cs2/api_reference/lua/base#number) | 884 (0x0374) | - | - | `MNotSaved` |
| `m_nWaterType` | [number](/cs2/api_reference/lua/base#number) | 888 (0x0378) | - | - | `MNotSaved` |
| `m_bInterpolateEvenWithNoModel` | [boolean](/cs2/api_reference/lua/base#boolean) | 889 (0x0379) | - | - | `MNotSaved` |
| `m_bPredictionEligible` | [boolean](/cs2/api_reference/lua/base#boolean) | 890 (0x037A) | - | - | `MNotSaved` |
| `m_bApplyLayerMatchIDToModel` | [boolean](/cs2/api_reference/lua/base#boolean) | 891 (0x037B) | - | - | `MNotSaved` |
| `m_tokLayerMatchID` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 892 (0x037C) | - | - | `MNotSaved` |
| `m_nSubclassID` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 896 (0x0380) | - | - | - |
| `m_nSimulationTick` | [number](/cs2/api_reference/lua/base#number) | 912 (0x0390) | - | - | `MNotSaved` |
| `m_iCurrentThinkContext` | [number](/cs2/api_reference/lua/base#number) | 916 (0x0394) | - | - | `MNotSaved` |
| `m_aThinkFunctions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[thinkfunc\_t](/cs2/dumped_data/schema/server/thinkfunc_t)&gt; | 920 (0x0398) | - | - | `MNotSaved` |
| `m_bDisabledContextThinks` | [boolean](/cs2/api_reference/lua/base#boolean) | 944 (0x03B0) | - | - | - |
| `m_flAnimTime` | [number](/cs2/api_reference/lua/base#number) | 948 (0x03B4) | - | - | `MNotSaved` |
| `m_flSimulationTime` | [number](/cs2/api_reference/lua/base#number) | 952 (0x03B8) | - | - | `MNotSaved` |
| `m_nSceneObjectOverrideFlags` | [number](/cs2/api_reference/lua/base#number) | 956 (0x03BC) | - | - | - |
| `m_bHasSuccessfullyInterpolated` | [boolean](/cs2/api_reference/lua/base#boolean) | 957 (0x03BD) | - | - | `MNotSaved` |
| `m_bHasAddedVarsToInterpolation` | [boolean](/cs2/api_reference/lua/base#boolean) | 958 (0x03BE) | - | - | `MNotSaved` |
| `m_bRenderEvenWhenNotSuccessfullyInterpolated` | [boolean](/cs2/api_reference/lua/base#boolean) | 959 (0x03BF) | - | - | `MNotSaved` |
| `m_nInterpolationLatchDirtyFlags` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 960 (0x03C0) | - | - | `MNotSaved` |
| `m_ListEntry` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 11&gt; | 968 (0x03C8) | - | - | `MNotSaved` |
| `m_flCreateTime` | [number](/cs2/api_reference/lua/base#number) | 992 (0x03E0) | - | - | `MNotSaved` |
| `m_EntClientFlags` | [number](/cs2/api_reference/lua/base#number) | 996 (0x03E4) | - | - | `MNotSaved` |
| `m_bClientSideRagdoll` | [boolean](/cs2/api_reference/lua/base#boolean) | 998 (0x03E6) | - | - | `MNotSaved` |
| `m_iTeamNum` | [number](/cs2/api_reference/lua/base#number) | 999 (0x03E7) | - | - | `MNotSaved` |
| `m_spawnflags` | [number](/cs2/api_reference/lua/base#number) | 1000 (0x03E8) | - | - | - |
| `m_nNextThinkTick` | [number](/cs2/api_reference/lua/base#number) | 1004 (0x03EC) | - | - | `MNotSaved` |
| `m_fFlags` | [number](/cs2/api_reference/lua/base#number) | 1012 (0x03F4) | - | - | `MSaveBehavior` |
| `m_vecAbsVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1016 (0x03F8) | - | - | `MNotSaved` |
| `m_vecServerVelocity` | [CNetworkVelocityVector](/cs2/dumped_data/schema/server/CNetworkVelocityVector) | 1028 (0x0404) | - | - | `MNotSaved` |
| `m_vecVelocity` | [CNetworkVelocityVector](/cs2/dumped_data/schema/server/CNetworkVelocityVector) | 1072 (0x0430) | - | - | - |
| `m_vecBaseVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1296 (0x0510) | - | - | `MNotSaved` |
| `m_hEffectEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1308 (0x051C) | - | - | `MNotSaved` |
| `m_hOwnerEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1312 (0x0520) | - | - | - |
| `m_MoveCollide` | [MoveCollide\_t](/cs2/dumped_data/schema/server/MoveCollide_t) | 1316 (0x0524) | - | - | `MNotSaved` |
| `m_MoveType` | [MoveType\_t](/cs2/dumped_data/schema/server/MoveType_t) | 1317 (0x0525) | - | - | - |
| `m_nActualMoveType` | [MoveType\_t](/cs2/dumped_data/schema/server/MoveType_t) | 1318 (0x0526) | - | - | - |
| `m_flWaterLevel` | [number](/cs2/api_reference/lua/base#number) | 1320 (0x0528) | - | - | `MNotSaved` |
| `m_fEffects` | [number](/cs2/api_reference/lua/base#number) | 1324 (0x052C) | - | - | `MNotSaved` |
| `m_hGroundEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1328 (0x0530) | - | - | `MNotSaved` |
| `m_nGroundBodyIndex` | [number](/cs2/api_reference/lua/base#number) | 1332 (0x0534) | - | - | `MNotSaved` |
| `m_flFriction` | [number](/cs2/api_reference/lua/base#number) | 1336 (0x0538) | - | - | `MNotSaved` |
| `m_flElasticity` | [number](/cs2/api_reference/lua/base#number) | 1340 (0x053C) | - | - | `MNotSaved` |
| `m_flGravityScale` | [number](/cs2/api_reference/lua/base#number) | 1344 (0x0540) | - | - | `MNotSaved` |
| `m_flTimeScale` | [number](/cs2/api_reference/lua/base#number) | 1348 (0x0544) | - | - | `MNotSaved` |
| `m_bAnimatedEveryTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 1352 (0x0548) | - | - | `MNotSaved` |
| `m_bGravityDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1353 (0x0549) | - | - | - |
| `m_flNavIgnoreUntilTime` | [number](/cs2/api_reference/lua/base#number) | 1356 (0x054C) | - | - | `MNotSaved` |
| `m_hThink` | [number](/cs2/api_reference/lua/base#number) | 1360 (0x0550) | - | - | `MNotSaved` |
| `m_fBBoxVisFlags` | [number](/cs2/api_reference/lua/base#number) | 1376 (0x0560) | - | - | `MNotSaved` |
| `m_flActualGravityScale` | [number](/cs2/api_reference/lua/base#number) | 1380 (0x0564) | - | - | - |
| `m_bGravityActuallyDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1384 (0x0568) | - | - | - |
| `m_bPredictable` | [boolean](/cs2/api_reference/lua/base#boolean) | 1385 (0x0569) | - | - | `MNotSaved` |
| `m_bRenderWithViewModels` | [boolean](/cs2/api_reference/lua/base#boolean) | 1386 (0x056A) | - | - | - |
| `m_nFirstPredictableCommand` | [number](/cs2/api_reference/lua/base#number) | 1388 (0x056C) | - | - | `MNotSaved` |
| `m_nLastPredictableCommand` | [number](/cs2/api_reference/lua/base#number) | 1392 (0x0570) | - | - | `MNotSaved` |
| `m_hOldMoveParent` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1396 (0x0574) | - | - | `MNotSaved` |
| `m_Particles` | [CParticleProperty](/cs2/dumped_data/schema/particleslib/CParticleProperty) | 1400 (0x0578) | - | - | `MNotSaved` |
| `m_vecAngVelocity` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 1448 (0x05A8) | - | - | - |
| `m_DataChangeEventRef` | [number](/cs2/api_reference/lua/base#number) | 1460 (0x05B4) | - | - | `MNotSaved` |
| `m_dependencies` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Entity](/cs2/api_reference/engine/entity#entity-1)&gt; | 1464 (0x05B8) | - | - | `MNotSaved` |
| `m_nCreationTick` | [number](/cs2/api_reference/lua/base#number) | 1488 (0x05D0) | - | - | `MNotSaved` |
| `m_bAnimTimeChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 1505 (0x05E1) | - | - | `MNotSaved` |
| `m_bSimulationTimeChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 1506 (0x05E2) | - | - | `MNotSaved` |
| `m_sUniqueHammerID` | [string](/cs2/api_reference/lua/base#string) | 1520 (0x05F0) | - | - | `MNotSaved` |
| `m_nBloodType` | [BloodType](/cs2/dumped_data/schema/server/BloodType) | 1528 (0x05F8) | - | - | - |

## Inherited Fields From CBasePlayerController

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CommandContext` | [C\_CommandContext](/cs2/dumped_data/schema/client/C_CommandContext) | 1544 (0x0608) | - | - | `MNotSaved` |
| `m_nInButtonsWhichAreToggles` | [integer](/cs2/api_reference/lua/base#integer) | 1712 (0x06B0) | - | - | `MNotSaved` |
| `m_nTickBase` | [number](/cs2/api_reference/lua/base#number) | 1720 (0x06B8) | - | - | `MNotSaved` |
| `m_hPawn` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1724 (0x06BC) | - | - | - |
| `m_bKnownTeamMismatch` | [boolean](/cs2/api_reference/lua/base#boolean) | 1728 (0x06C0) | - | - | - |
| `m_hPredictedPawn` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1732 (0x06C4) | - | - | `MNotSaved` |
| `m_nSplitScreenSlot` | [value.View](/cs2/api_reference/engine/value#valueview) | 1740 (0x06CC) | - | - | `MNotSaved` |
| `m_hSplitOwner` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1744 (0x06D0) | - | - | `MNotSaved` |
| `m_hSplitScreenPlayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController)&gt; | 1752 (0x06D8) | - | - | `MNotSaved` |
| `m_bIsHLTV` | [boolean](/cs2/api_reference/lua/base#boolean) | 1776 (0x06F0) | - | - | - |
| `m_iConnected` | [PlayerConnectedState](/cs2/dumped_data/schema/server/PlayerConnectedState) | 1780 (0x06F4) | - | - | `MNotSaved` |
| `m_iMostConnected` | [PlayerConnectedState](/cs2/dumped_data/schema/server/PlayerConnectedState) | 1784 (0x06F8) | - | - | `MNotSaved` |
| `m_iszPlayerName` | [string](/cs2/api_reference/lua/base#string) | 1788 (0x06FC) | - | - | `MNotSaved` |
| `m_steamID` | [integer](/cs2/api_reference/lua/base#integer) | 1928 (0x0788) | - | - | `MNotSaved` |
| `m_bIsLocalPlayerController` | [boolean](/cs2/api_reference/lua/base#boolean) | 1936 (0x0790) | - | - | `MNotSaved` |
| `m_bNoClipEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1937 (0x0791) | - | - | - |
| `m_iDesiredFOV` | [number](/cs2/api_reference/lua/base#number) | 1940 (0x0794) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawnBase](/cs2/dumped_data/schema/client/C_CSPlayerPawnBase) | `m_hOriginalController` | client | - |
| [CDamageRecord](/cs2/dumped_data/schema/client/CDamageRecord) | `m_hPlayerControllerDamager` | client | - |
| [CDamageRecord](/cs2/dumped_data/schema/client/CDamageRecord) | `m_hPlayerControllerRecipient` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | class | - |

