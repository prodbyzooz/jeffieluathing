> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSmokeGrenadeProjectile"
navbar: dynamic
asidebar: hide
---
# CSmokeGrenadeProjectile

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `11856 (0x2E50)`
- Size bytes: `11856`
- Parent: `CBaseCSGrenadeProjectile`
- Inherited fields: `178`
- Product: Counter-Strike 2

## Inheritance

- [CBaseCSGrenadeProjectile](/cs2/dumped_data/schema/server/CBaseCSGrenadeProjectile) (class)
- [CBaseGrenade](/cs2/dumped_data/schema/server/CBaseGrenade) (class)
- [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) (class)
- [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nSmokeEffectTickBegin` | [number](/cs2/api_reference/lua/base#number) | 2920 (0x0B68) | - | - | - |
| `m_bDidSmokeEffect` | [boolean](/cs2/api_reference/lua/base#boolean) | 2924 (0x0B6C) | - | - | - |
| `m_nRandomSeed` | [number](/cs2/api_reference/lua/base#number) | 2928 (0x0B70) | - | - | - |
| `m_vSmokeColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2932 (0x0B74) | - | - | - |
| `m_vSmokeDetonationPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2944 (0x0B80) | - | - | - |
| `m_VoxelFrameData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 2960 (0x0B90) | - | - | - |
| `m_nVoxelFrameDataSize` | [number](/cs2/api_reference/lua/base#number) | 2984 (0x0BA8) | - | - | - |
| `m_nVoxelUpdate` | [number](/cs2/api_reference/lua/base#number) | 2988 (0x0BAC) | - | - | - |
| `m_nSmokeLightProbeRegen` | [number](/cs2/api_reference/lua/base#number) | 2992 (0x0BB0) | - | - | - |
| `m_flLastBounce` | [number](/cs2/api_reference/lua/base#number) | 2996 (0x0BB4) | - | - | - |
| `m_fllastSimulationTime` | [number](/cs2/api_reference/lua/base#number) | 3000 (0x0BB8) | - | - | - |
| `m_bExplodeFromInferno` | [boolean](/cs2/api_reference/lua/base#boolean) | 11840 (0x2E40) | - | - | - |
| `m_bDidGroundScorch` | [boolean](/cs2/api_reference/lua/base#boolean) | 11841 (0x2E41) | - | - | - |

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

## Inherited Fields From CBaseGrenade

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bDamageDetonating` | [boolean](/cs2/api_reference/lua/base#boolean) | 2632 (0x0A48) | - | - | - |
| `m_OnPlayerPickup` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2640 (0x0A50) | - | - | - |
| `m_OnExplode` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2664 (0x0A68) | - | - | - |
| `m_bHasWarnedAI` | [boolean](/cs2/api_reference/lua/base#boolean) | 2688 (0x0A80) | - | - | - |
| `m_bIsSmokeGrenade` | [boolean](/cs2/api_reference/lua/base#boolean) | 2689 (0x0A81) | - | - | - |
| `m_bIsLive` | [boolean](/cs2/api_reference/lua/base#boolean) | 2690 (0x0A82) | - | - | - |
| `m_DmgRadius` | [number](/cs2/api_reference/lua/base#number) | 2692 (0x0A84) | - | - | - |
| `m_flDetonateTime` | [number](/cs2/api_reference/lua/base#number) | 2696 (0x0A88) | - | - | - |
| `m_flWarnAITime` | [number](/cs2/api_reference/lua/base#number) | 2700 (0x0A8C) | - | - | - |
| `m_flDamage` | [number](/cs2/api_reference/lua/base#number) | 2704 (0x0A90) | - | - | - |
| `m_iszBounceSound` | [string](/cs2/api_reference/lua/base#string) | 2712 (0x0A98) | - | - | - |
| `m_ExplosionSound` | [string](/cs2/api_reference/lua/base#string) | 2720 (0x0AA0) | - | - | - |
| `m_hThrower` | [value.View](/cs2/api_reference/engine/value#valueview) | 2728 (0x0AA8) | - | - | - |
| `m_flNextAttack` | [number](/cs2/api_reference/lua/base#number) | 2752 (0x0AC0) | - | - | - |
| `m_hOriginalThrower` | [value.View](/cs2/api_reference/engine/value#valueview) | 2756 (0x0AC4) | - | - | - |

## Inherited Fields From CBaseCSGrenadeProjectile

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vInitialPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2768 (0x0AD0) | - | - | - |
| `m_vInitialVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2780 (0x0ADC) | - | - | - |
| `m_nBounces` | [number](/cs2/api_reference/lua/base#number) | 2792 (0x0AE8) | - | - | - |
| `m_nExplodeEffectIndex` | [value.View](/cs2/api_reference/engine/value#valueview) | 2800 (0x0AF0) | - | - | - |
| `m_nExplodeEffectTickBegin` | [number](/cs2/api_reference/lua/base#number) | 2808 (0x0AF8) | - | - | - |
| `m_vecExplodeEffectOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2812 (0x0AFC) | - | - | - |
| `m_flSpawnTime` | [number](/cs2/api_reference/lua/base#number) | 2824 (0x0B08) | - | - | - |
| `m_unOGSExtraFlags` | [number](/cs2/api_reference/lua/base#number) | 2828 (0x0B0C) | - | - | - |
| `m_bDetonationRecorded` | [boolean](/cs2/api_reference/lua/base#boolean) | 2829 (0x0B0D) | - | - | - |
| `m_nItemIndex` | [number](/cs2/api_reference/lua/base#number) | 2830 (0x0B0E) | - | - | - |
| `m_vecOriginalSpawnLocation` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2832 (0x0B10) | - | - | - |
| `m_flLastBounceSoundTime` | [number](/cs2/api_reference/lua/base#number) | 2844 (0x0B1C) | - | - | - |
| `m_vecGrenadeSpin` | [RotationVector](/cs2/api_reference/mathlib/euler#rotationvector) | 2848 (0x0B20) | - | - | - |
| `m_vecLastHitSurfaceNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2860 (0x0B2C) | - | - | - |
| `m_nTicksAtZeroVelocity` | [number](/cs2/api_reference/lua/base#number) | 2872 (0x0B38) | - | - | - |
| `m_bHasEverHitEnemy` | [boolean](/cs2/api_reference/lua/base#boolean) | 2876 (0x0B3C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_SmokeGrenadeProjectile](/cs2/dumped_data/schema/client/C_SmokeGrenadeProjectile) | class | - |

