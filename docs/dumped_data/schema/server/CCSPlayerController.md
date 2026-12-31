> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `2744 (0x0AB8)`
- Size bytes: `2744`
- Parent: `CBasePlayerController`
- Inherited fields: `113`
- Product: Counter-Strike 2

## Inheritance

- [CBasePlayerController](/cs2/dumped_data/schema/server/CBasePlayerController) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pInGameMoneyServices` | [CCSPlayerController\_InGameMoneyServices](/cs2/dumped_data/schema/server/CCSPlayerController_InGameMoneyServices)? | 2024 (0x07E8) | - | - | - |
| `m_pInventoryServices` | [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/server/CCSPlayerController_InventoryServices)? | 2032 (0x07F0) | - | - | - |
| `m_pActionTrackingServices` | [CCSPlayerController\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayerController_ActionTrackingServices)? | 2040 (0x07F8) | - | - | - |
| `m_pDamageServices` | [CCSPlayerController\_DamageServices](/cs2/dumped_data/schema/server/CCSPlayerController_DamageServices)? | 2048 (0x0800) | - | - | - |
| `m_iPing` | [number](/cs2/api_reference/lua/base#number) | 2056 (0x0808) | - | - | - |
| `m_bHasCommunicationAbuseMute` | [boolean](/cs2/api_reference/lua/base#boolean) | 2060 (0x080C) | - | - | - |
| `m_uiCommunicationMuteFlags` | [number](/cs2/api_reference/lua/base#number) | 2064 (0x0810) | - | - | - |
| `m_szCrosshairCodes` | [string](/cs2/api_reference/lua/base#string) | 2072 (0x0818) | - | - | - |
| `m_iPendingTeamNum` | [number](/cs2/api_reference/lua/base#number) | 2080 (0x0820) | - | - | - |
| `m_flForceTeamTime` | [number](/cs2/api_reference/lua/base#number) | 2084 (0x0824) | - | - | - |
| `m_iCompTeammateColor` | [number](/cs2/api_reference/lua/base#number) | 2088 (0x0828) | - | - | - |
| `m_bEverPlayedOnTeam` | [boolean](/cs2/api_reference/lua/base#boolean) | 2092 (0x082C) | - | - | - |
| `m_bAttemptedToGetColor` | [boolean](/cs2/api_reference/lua/base#boolean) | 2093 (0x082D) | - | - | - |
| `m_iTeammatePreferredColor` | [number](/cs2/api_reference/lua/base#number) | 2096 (0x0830) | - | - | - |
| `m_bTeamChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 2100 (0x0834) | - | - | - |
| `m_bInSwitchTeam` | [boolean](/cs2/api_reference/lua/base#boolean) | 2101 (0x0835) | - | - | - |
| `m_bHasSeenJoinGame` | [boolean](/cs2/api_reference/lua/base#boolean) | 2102 (0x0836) | - | - | - |
| `m_bJustBecameSpectator` | [boolean](/cs2/api_reference/lua/base#boolean) | 2103 (0x0837) | - | - | - |
| `m_bSwitchTeamsOnNextRoundReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 2104 (0x0838) | - | - | - |
| `m_bRemoveAllItemsOnNextRoundReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 2105 (0x0839) | - | - | - |
| `m_flLastJoinTeamTime` | [number](/cs2/api_reference/lua/base#number) | 2108 (0x083C) | - | - | - |
| `m_szClan` | [string](/cs2/api_reference/lua/base#string) | 2112 (0x0840) | - | - | - |
| `m_unClanId32bit` | [number](/cs2/api_reference/lua/base#number) | 2120 (0x0848) | - | - | - |
| `m_iCoachingTeam` | [number](/cs2/api_reference/lua/base#number) | 2124 (0x084C) | - | - | - |
| `m_nPlayerDominated` | [integer](/cs2/api_reference/lua/base#integer) | 2128 (0x0850) | - | - | - |
| `m_nPlayerDominatingMe` | [integer](/cs2/api_reference/lua/base#integer) | 2136 (0x0858) | - | - | - |
| `m_iCompetitiveRanking` | [number](/cs2/api_reference/lua/base#number) | 2144 (0x0860) | - | - | - |
| `m_iCompetitiveWins` | [number](/cs2/api_reference/lua/base#number) | 2148 (0x0864) | - | - | - |
| `m_iCompetitiveRankType` | [number](/cs2/api_reference/lua/base#number) | 2152 (0x0868) | - | - | - |
| `m_iCompetitiveRankingPredicted_Win` | [number](/cs2/api_reference/lua/base#number) | 2156 (0x086C) | - | - | - |
| `m_iCompetitiveRankingPredicted_Loss` | [number](/cs2/api_reference/lua/base#number) | 2160 (0x0870) | - | - | - |
| `m_iCompetitiveRankingPredicted_Tie` | [number](/cs2/api_reference/lua/base#number) | 2164 (0x0874) | - | - | - |
| `m_nEndMatchNextMapVote` | [number](/cs2/api_reference/lua/base#number) | 2168 (0x0878) | - | - | - |
| `m_unActiveQuestId` | [number](/cs2/api_reference/lua/base#number) | 2172 (0x087C) | - | - | - |
| `m_rtActiveMissionPeriod` | [number](/cs2/api_reference/lua/base#number) | 2176 (0x0880) | - | - | - |
| `m_nQuestProgressReason` | [QuestProgress.Reason](/cs2/dumped_data/schema/server/QuestProgress::Reason) | 2180 (0x0884) | - | - | - |
| `m_unPlayerTvControlFlags` | [number](/cs2/api_reference/lua/base#number) | 2184 (0x0888) | - | - | - |
| `m_iDraftIndex` | [number](/cs2/api_reference/lua/base#number) | 2232 (0x08B8) | - | - | - |
| `m_msQueuedModeDisconnectionTimestamp` | [number](/cs2/api_reference/lua/base#number) | 2236 (0x08BC) | - | - | - |
| `m_uiAbandonRecordedReason` | [number](/cs2/api_reference/lua/base#number) | 2240 (0x08C0) | - | - | - |
| `m_eNetworkDisconnectionReason` | [number](/cs2/api_reference/lua/base#number) | 2244 (0x08C4) | - | - | - |
| `m_bCannotBeKicked` | [boolean](/cs2/api_reference/lua/base#boolean) | 2248 (0x08C8) | - | - | - |
| `m_bEverFullyConnected` | [boolean](/cs2/api_reference/lua/base#boolean) | 2249 (0x08C9) | - | - | - |
| `m_bAbandonAllowsSurrender` | [boolean](/cs2/api_reference/lua/base#boolean) | 2250 (0x08CA) | - | - | - |
| `m_bAbandonOffersInstantSurrender` | [boolean](/cs2/api_reference/lua/base#boolean) | 2251 (0x08CB) | - | - | - |
| `m_bDisconnection1MinWarningPrinted` | [boolean](/cs2/api_reference/lua/base#boolean) | 2252 (0x08CC) | - | - | - |
| `m_bScoreReported` | [boolean](/cs2/api_reference/lua/base#boolean) | 2253 (0x08CD) | - | - | - |
| `m_nDisconnectionTick` | [number](/cs2/api_reference/lua/base#number) | 2256 (0x08D0) | - | - | - |
| `m_bControllingBot` | [boolean](/cs2/api_reference/lua/base#boolean) | 2272 (0x08E0) | - | - | - |
| `m_bHasControlledBotThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 2273 (0x08E1) | - | - | - |
| `m_bHasBeenControlledByPlayerThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 2274 (0x08E2) | - | - | - |
| `m_nBotsControlledThisRound` | [number](/cs2/api_reference/lua/base#number) | 2276 (0x08E4) | - | - | - |
| `m_bCanControlObservedBot` | [boolean](/cs2/api_reference/lua/base#boolean) | 2280 (0x08E8) | - | - | - |
| `m_hPlayerPawn` | [value.View](/cs2/api_reference/engine/value#valueview) | 2284 (0x08EC) | - | - | - |
| `m_hObserverPawn` | [value.View](/cs2/api_reference/engine/value#valueview) | 2288 (0x08F0) | - | - | - |
| `m_DesiredObserverMode` | [number](/cs2/api_reference/lua/base#number) | 2292 (0x08F4) | - | - | - |
| `m_hDesiredObserverTarget` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 2296 (0x08F8) | - | - | - |
| `m_bPawnIsAlive` | [boolean](/cs2/api_reference/lua/base#boolean) | 2300 (0x08FC) | - | - | - |
| `m_iPawnHealth` | [number](/cs2/api_reference/lua/base#number) | 2304 (0x0900) | - | - | - |
| `m_iPawnArmor` | [number](/cs2/api_reference/lua/base#number) | 2308 (0x0904) | - | - | - |
| `m_bPawnHasDefuser` | [boolean](/cs2/api_reference/lua/base#boolean) | 2312 (0x0908) | - | - | - |
| `m_bPawnHasHelmet` | [boolean](/cs2/api_reference/lua/base#boolean) | 2313 (0x0909) | - | - | - |
| `m_nPawnCharacterDefIndex` | [number](/cs2/api_reference/lua/base#number) | 2314 (0x090A) | - | - | - |
| `m_iPawnLifetimeStart` | [number](/cs2/api_reference/lua/base#number) | 2316 (0x090C) | - | - | - |
| `m_iPawnLifetimeEnd` | [number](/cs2/api_reference/lua/base#number) | 2320 (0x0910) | - | - | - |
| `m_iPawnBotDifficulty` | [number](/cs2/api_reference/lua/base#number) | 2324 (0x0914) | - | - | - |
| `m_hOriginalControllerOfCurrentPawn` | [value.View](/cs2/api_reference/engine/value#valueview) | 2328 (0x0918) | - | - | - |
| `m_iScore` | [number](/cs2/api_reference/lua/base#number) | 2332 (0x091C) | - | - | - |
| `m_iRoundScore` | [number](/cs2/api_reference/lua/base#number) | 2336 (0x0920) | - | - | - |
| `m_iRoundsWon` | [number](/cs2/api_reference/lua/base#number) | 2340 (0x0924) | - | - | - |
| `m_recentKillQueue` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 8&gt; | 2344 (0x0928) | - | - | - |
| `m_nFirstKill` | [number](/cs2/api_reference/lua/base#number) | 2352 (0x0930) | - | - | - |
| `m_nKillCount` | [number](/cs2/api_reference/lua/base#number) | 2353 (0x0931) | - | - | - |
| `m_bMvpNoMusic` | [boolean](/cs2/api_reference/lua/base#boolean) | 2354 (0x0932) | - | - | - |
| `m_eMvpReason` | [number](/cs2/api_reference/lua/base#number) | 2356 (0x0934) | - | - | - |
| `m_iMusicKitID` | [number](/cs2/api_reference/lua/base#number) | 2360 (0x0938) | - | - | - |
| `m_iMusicKitMVPs` | [number](/cs2/api_reference/lua/base#number) | 2364 (0x093C) | - | - | - |
| `m_iMVPs` | [number](/cs2/api_reference/lua/base#number) | 2368 (0x0940) | - | - | - |
| `m_nUpdateCounter` | [number](/cs2/api_reference/lua/base#number) | 2372 (0x0944) | - | - | - |
| `m_flSmoothedPing` | [number](/cs2/api_reference/lua/base#number) | 2376 (0x0948) | - | - | - |
| `m_lastHeldVoteTimer` | [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) | 2384 (0x0950) | - | - | - |
| `m_bShowHints` | [boolean](/cs2/api_reference/lua/base#boolean) | 2408 (0x0968) | - | - | - |
| `m_iNextTimeCheck` | [number](/cs2/api_reference/lua/base#number) | 2412 (0x096C) | - | - | - |
| `m_bJustDidTeamKill` | [boolean](/cs2/api_reference/lua/base#boolean) | 2416 (0x0970) | - | - | - |
| `m_bPunishForTeamKill` | [boolean](/cs2/api_reference/lua/base#boolean) | 2417 (0x0971) | - | - | - |
| `m_bGaveTeamDamageWarning` | [boolean](/cs2/api_reference/lua/base#boolean) | 2418 (0x0972) | - | - | - |
| `m_bGaveTeamDamageWarningThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 2419 (0x0973) | - | - | - |
| `m_dblLastReceivedPacketPlatFloatTime` | [number](/cs2/api_reference/lua/base#number) | 2424 (0x0978) | - | - | - |
| `m_LastTeamDamageWarningTime` | [number](/cs2/api_reference/lua/base#number) | 2432 (0x0980) | - | - | - |
| `m_LastTimePlayerWasDisconnectedForPawnsRemove` | [number](/cs2/api_reference/lua/base#number) | 2436 (0x0984) | - | - | - |
| `m_nSuspiciousHitCount` | [number](/cs2/api_reference/lua/base#number) | 2440 (0x0988) | - | - | - |
| `m_nNonSuspiciousHitStreak` | [number](/cs2/api_reference/lua/base#number) | 2444 (0x098C) | - | - | - |
| `m_bFireBulletsSeedSynchronized` | [boolean](/cs2/api_reference/lua/base#boolean) | 2617 (0x0A39) | - | - | - |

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

## Inherited Fields From CBasePlayerController

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInButtonsWhichAreToggles` | [integer](/cs2/api_reference/lua/base#integer) | 1200 (0x04B0) | - | - | `MNotSaved` |
| `m_nTickBase` | [number](/cs2/api_reference/lua/base#number) | 1208 (0x04B8) | - | - | `MNotSaved` |
| `m_hPawn` | [value.View](/cs2/api_reference/engine/value#valueview) | 1248 (0x04E0) | - | - | - |
| `m_bKnownTeamMismatch` | [boolean](/cs2/api_reference/lua/base#boolean) | 1252 (0x04E4) | - | - | - |
| `m_nSplitScreenSlot` | [value.View](/cs2/api_reference/engine/value#valueview) | 1260 (0x04EC) | - | - | `MNotSaved` |
| `m_hSplitOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 1264 (0x04F0) | - | - | `MNotSaved` |
| `m_hSplitScreenPlayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 1272 (0x04F8) | - | - | `MNotSaved` |
| `m_bIsHLTV` | [boolean](/cs2/api_reference/lua/base#boolean) | 1296 (0x0510) | - | - | - |
| `m_iConnected` | [PlayerConnectedState](/cs2/dumped_data/schema/server/PlayerConnectedState) | 1300 (0x0514) | - | - | `MNotSaved` |
| `m_iMostConnected` | [PlayerConnectedState](/cs2/dumped_data/schema/server/PlayerConnectedState) | 1304 (0x0518) | - | - | `MNotSaved` |
| `m_iszPlayerName` | [string](/cs2/api_reference/lua/base#string) | 1308 (0x051C) | - | - | `MNotSaved` |
| `m_szNetworkIDString` | [string](/cs2/api_reference/lua/base#string) | 1440 (0x05A0) | - | - | `MNotSaved` |
| `m_fLerpTime` | [number](/cs2/api_reference/lua/base#number) | 1448 (0x05A8) | - | - | `MNotSaved` |
| `m_bLagCompensation` | [boolean](/cs2/api_reference/lua/base#boolean) | 1452 (0x05AC) | - | - | `MNotSaved` |
| `m_bPredict` | [boolean](/cs2/api_reference/lua/base#boolean) | 1453 (0x05AD) | - | - | `MNotSaved` |
| `m_bIsLowViolence` | [boolean](/cs2/api_reference/lua/base#boolean) | 1460 (0x05B4) | - | - | `MNotSaved` |
| `m_bGamePaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 1461 (0x05B5) | - | - | `MNotSaved` |
| `m_iIgnoreGlobalChat` | [ChatIgnoreType\_t](/cs2/dumped_data/schema/server/ChatIgnoreType_t) | 1776 (0x06F0) | - | - | `MNotSaved` |
| `m_flLastPlayerTalkTime` | [number](/cs2/api_reference/lua/base#number) | 1780 (0x06F4) | - | - | `MKV3TransferSaveOpsForField`: "GetEngineTimeSaveRestoreOps" |
| `m_flLastEntitySteadyState` | [number](/cs2/api_reference/lua/base#number) | 1784 (0x06F8) | - | - | `MNotSaved` |
| `m_nAvailableEntitySteadyState` | [number](/cs2/api_reference/lua/base#number) | 1788 (0x06FC) | - | - | `MNotSaved` |
| `m_bHasAnySteadyStateEnts` | [boolean](/cs2/api_reference/lua/base#boolean) | 1792 (0x0700) | - | - | `MNotSaved` |
| `m_steamID` | [integer](/cs2/api_reference/lua/base#integer) | 1808 (0x0710) | - | - | `MNotSaved` |
| `m_bNoClipEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1816 (0x0718) | - | - | - |
| `m_iDesiredFOV` | [number](/cs2/api_reference/lua/base#number) | 1820 (0x071C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBot](/cs2/dumped_data/schema/server/CBot) | `m_pController` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController) | class | - |

