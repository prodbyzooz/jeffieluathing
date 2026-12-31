> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSoundOpvarSetDomeEntity"
navbar: dynamic
asidebar: hide
---
# CSoundOpvarSetDomeEntity

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1888 (0x0760)`
- Size bytes: `1888`
- Parent: `CSoundOpvarSetPointEntity`
- Inherited fields: `123`
- Product: Counter-Strike 2

## Inheritance

- [CSoundOpvarSetPointEntity](/cs2/dumped_data/schema/server/CSoundOpvarSetPointEntity) (class)
- [CSoundOpvarSetPointBase](/cs2/dumped_data/schema/server/CSoundOpvarSetPointBase) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_arDirections` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 1600 (0x0640) | - | - | `MNotSaved` |
| `m_arOpenness` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1624 (0x0658) | - | - | `MNotSaved` |
| `m_arNeighbors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1648 (0x0670) | - | - | `MNotSaved` |
| `m_nCurrentIndex` | [number](/cs2/api_reference/lua/base#number) | 1672 (0x0688) | - | - | `MNotSaved` |
| `m_arClusterParent` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1680 (0x0690) | - | - | `MNotSaved` |
| `m_arClusterSize` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1704 (0x06A8) | - | - | `MNotSaved` |
| `m_arClusterWeight` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 1728 (0x06C0) | - | - | `MNotSaved` |
| `m_arClusterDirSum` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 1752 (0x06D8) | - | - | `MNotSaved` |
| `m_nClusterIndex` | [number](/cs2/api_reference/lua/base#number) | 1776 (0x06F0) | - | - | `MNotSaved` |
| `m_flClusteredOpenness` | [number](/cs2/api_reference/lua/base#number) | 1780 (0x06F4) | - | - | `MNotSaved` |
| `m_vClusterDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1784 (0x06F8) | - | - | `MNotSaved` |
| `m_vSmoothedOpenDir` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1796 (0x0704) | - | - | `MNotSaved` |
| `m_nDirWarmupThinksRemaining` | [number](/cs2/api_reference/lua/base#number) | 1808 (0x0710) | - | - | `MNotSaved` |
| `m_vLastTraceOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1812 (0x0714) | - | - | `MNotSaved` |
| `m_bTraceOriginValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 1824 (0x0720) | - | - | `MNotSaved` |
| `m_nCatchUpThinksRemaining` | [number](/cs2/api_reference/lua/base#number) | 1828 (0x0724) | - | - | `MNotSaved` |
| `m_bDiscontinuityPending` | [boolean](/cs2/api_reference/lua/base#boolean) | 1832 (0x0728) | - | - | `MNotSaved` |
| `m_flSmoothedOpenness` | [number](/cs2/api_reference/lua/base#number) | 1836 (0x072C) | - | - | `MNotSaved` |
| `m_flLastSmoothTime` | [number](/cs2/api_reference/lua/base#number) | 1840 (0x0730) | - | - | `MNotSaved` |
| `m_flSize` | [number](/cs2/api_reference/lua/base#number) | 1844 (0x0734) | - | - | - |
| `m_nTotalDirections` | [number](/cs2/api_reference/lua/base#number) | 1848 (0x0738) | - | - | - |
| `m_nTracesPerFrame` | [number](/cs2/api_reference/lua/base#number) | 1852 (0x073C) | - | - | - |
| `m_bDomeMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 1856 (0x0740) | - | - | - |
| `m_bMultiWall` | [boolean](/cs2/api_reference/lua/base#boolean) | 1857 (0x0741) | - | - | - |
| `m_flWallTransmission` | [number](/cs2/api_reference/lua/base#number) | 1860 (0x0744) | - | - | - |
| `m_nClusterK` | [number](/cs2/api_reference/lua/base#number) | 1864 (0x0748) | - | - | - |
| `m_flClusterP` | [number](/cs2/api_reference/lua/base#number) | 1868 (0x074C) | - | - | - |
| `m_flClusterBlend` | [number](/cs2/api_reference/lua/base#number) | 1872 (0x0750) | - | - | - |
| `m_flOpennessExponent` | [number](/cs2/api_reference/lua/base#number) | 1876 (0x0754) | - | - | - |
| `m_flShoulderExponent` | [number](/cs2/api_reference/lua/base#number) | 1880 (0x0758) | - | - | - |
| `m_flSmoothHalfLife` | [number](/cs2/api_reference/lua/base#number) | 1884 (0x075C) | - | - | - |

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

## Inherited Fields From CSoundOpvarSetPointBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1192 (0x04A8) | - | - | - |
| `m_hSource` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1196 (0x04AC) | - | - | - |
| `m_iszSourceEntityName` | [string](/cs2/api_reference/lua/base#string) | 1224 (0x04C8) | - | - | - |
| `m_vLastPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1312 (0x0520) | - | - | `MNotSaved` |
| `m_flRefreshTime` | [number](/cs2/api_reference/lua/base#number) | 1324 (0x052C) | - | - | - |
| `m_iszStackName` | [string](/cs2/api_reference/lua/base#string) | 1328 (0x0530) | - | - | - |
| `m_iszOperatorName` | [string](/cs2/api_reference/lua/base#string) | 1336 (0x0538) | - | - | - |
| `m_iszOpvarName` | [string](/cs2/api_reference/lua/base#string) | 1344 (0x0540) | - | - | - |
| `m_iOpvarIndex` | [number](/cs2/api_reference/lua/base#number) | 1352 (0x0548) | - | - | - |
| `m_bUseAutoCompare` | [boolean](/cs2/api_reference/lua/base#boolean) | 1356 (0x054C) | - | - | - |
| `m_bFastRefresh` | [boolean](/cs2/api_reference/lua/base#boolean) | 1357 (0x054D) | - | - | - |

## Inherited Fields From CSoundOpvarSetPointEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OnEnter` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1360 (0x0550) | - | - | - |
| `m_OnExit` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1384 (0x0568) | - | - | - |
| `m_bAutoDisable` | [boolean](/cs2/api_reference/lua/base#boolean) | 1408 (0x0580) | - | - | - |
| `m_flDistanceMin` | [number](/cs2/api_reference/lua/base#number) | 1476 (0x05C4) | - | - | - |
| `m_flDistanceMax` | [number](/cs2/api_reference/lua/base#number) | 1480 (0x05C8) | - | - | - |
| `m_flDistanceMapMin` | [number](/cs2/api_reference/lua/base#number) | 1484 (0x05CC) | - | - | - |
| `m_flDistanceMapMax` | [number](/cs2/api_reference/lua/base#number) | 1488 (0x05D0) | - | - | - |
| `m_flOcclusionRadius` | [number](/cs2/api_reference/lua/base#number) | 1492 (0x05D4) | - | - | - |
| `m_flOcclusionMin` | [number](/cs2/api_reference/lua/base#number) | 1496 (0x05D8) | - | - | - |
| `m_flOcclusionMax` | [number](/cs2/api_reference/lua/base#number) | 1500 (0x05DC) | - | - | - |
| `m_flValSetOnDisable` | [number](/cs2/api_reference/lua/base#number) | 1504 (0x05E0) | - | - | - |
| `m_bSetValueOnDisable` | [boolean](/cs2/api_reference/lua/base#boolean) | 1508 (0x05E4) | - | - | - |
| `m_bReloading` | [boolean](/cs2/api_reference/lua/base#boolean) | 1509 (0x05E5) | - | - | `MNotSaved` |
| `m_nSimulationMode` | [number](/cs2/api_reference/lua/base#number) | 1512 (0x05E8) | - | - | - |
| `m_nVisibilitySamples` | [number](/cs2/api_reference/lua/base#number) | 1516 (0x05EC) | - | - | - |
| `m_vDynamicProxyPoint` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1520 (0x05F0) | - | - | - |
| `m_flDynamicMaximumOcclusion` | [number](/cs2/api_reference/lua/base#number) | 1532 (0x05FC) | - | - | - |
| `m_hDynamicEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1536 (0x0600) | - | - | - |
| `m_iszDynamicEntityName` | [string](/cs2/api_reference/lua/base#string) | 1544 (0x0608) | - | - | - |
| `m_flPathingDistanceNormFactor` | [number](/cs2/api_reference/lua/base#number) | 1552 (0x0610) | - | - | `MNotSaved` |
| `m_vPathingSourcePos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1556 (0x0614) | - | - | `MNotSaved` |
| `m_vPathingListenerPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1568 (0x0620) | - | - | `MNotSaved` |
| `m_vPathingDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1580 (0x062C) | - | - | `MNotSaved` |
| `m_nPathingSourceIndex` | [number](/cs2/api_reference/lua/base#number) | 1592 (0x0638) | - | - | `MNotSaved` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_SoundOpvarSetDomeEntity](/cs2/dumped_data/schema/client/C_SoundOpvarSetDomeEntity) | class | - |
| Deadlock | server | [CSoundOpvarSetDomeEntity](/deadlock/dumped_data/schema/server/CSoundOpvarSetDomeEntity) | class | differs |

