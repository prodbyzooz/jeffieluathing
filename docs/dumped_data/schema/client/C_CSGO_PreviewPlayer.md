> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_CSGO_PreviewPlayer"
navbar: dynamic
asidebar: hide
---
# C\_CSGO\_PreviewPlayer

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `14336 (0x3800)`
- Size bytes: `14336`
- Parent: `C_CSPlayerPawn`
- Inherited fields: `321`
- Product: Counter-Strike 2

## Inheritance

- [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) (class)
- [C\_CSPlayerPawnBase](/cs2/dumped_data/schema/client/C_CSPlayerPawnBase) (class)
- [C\_BasePlayerPawn](/cs2/dumped_data/schema/client/C_BasePlayerPawn) (class)
- [C\_BaseCombatCharacter](/cs2/dumped_data/schema/client/C_BaseCombatCharacter) (class)
- [CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph) (class)
- [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) (class)
- [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_animgraphCharacterModeString` | [string](/cs2/api_reference/lua/base#string) | 14160 (0x3750) | - | - | - |
| `m_flInitialModelScale` | [number](/cs2/api_reference/lua/base#number) | 14168 (0x3758) | - | - | - |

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

## Inherited Fields From C\_BaseModelEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CRenderComponent` | [CRenderComponent](/cs2/dumped_data/schema/client/CRenderComponent)? | 2808 (0x0AF8) | - | - | `MNotSaved` |
| `m_CHitboxComponent` | [CHitboxComponent](/cs2/dumped_data/schema/client/CHitboxComponent) | 2816 (0x0B00) | - | - | - |
| `m_pChoreoComponent` | [CChoreoComponent](/cs2/dumped_data/schema/client/CChoreoComponent)? | 2840 (0x0B18) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed0` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 2848 (0x0B20) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed1` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 2852 (0x0B24) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed2` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 2856 (0x0B28) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed3` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 2860 (0x0B2C) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed4` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 2864 (0x0B30) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed0_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 2868 (0x0B34) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed1_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 2872 (0x0B38) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed2_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 2876 (0x0B3C) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed3_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 2880 (0x0B40) | - | - | - |
| `m_nDestructiblePartInitialStateDestructed4_PartIndex` | [number](/cs2/api_reference/lua/base#number) | 2884 (0x0B44) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed0_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 2888 (0x0B48) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed1_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 2889 (0x0B49) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed2_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 2890 (0x0B4A) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed3_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 2891 (0x0B4B) | - | - | - |
| `m_bDestructiblePartInitialStateDestructed4_GenerateBreakpieces` | [boolean](/cs2/api_reference/lua/base#boolean) | 2892 (0x0B4C) | - | - | - |
| `m_pDestructiblePartsSystemComponent` | [CDestructiblePartsComponent](/cs2/dumped_data/schema/client/CDestructiblePartsComponent)? | 2896 (0x0B50) | - | - | - |
| `m_bInitModelEffects` | [boolean](/cs2/api_reference/lua/base#boolean) | 3192 (0x0C78) | - | - | `MNotSaved` |
| `m_bDoingModelEffects` | [boolean](/cs2/api_reference/lua/base#boolean) | 3193 (0x0C79) | - | - | `MNotSaved` |
| `m_iOldHealth` | [number](/cs2/api_reference/lua/base#number) | 3196 (0x0C7C) | - | - | `MNotSaved` |
| `m_nRenderMode` | [RenderMode\_t](/cs2/dumped_data/schema/server/RenderMode_t) | 3200 (0x0C80) | - | - | - |
| `m_nRenderFX` | [RenderFx\_t](/cs2/dumped_data/schema/server/RenderFx_t) | 3201 (0x0C81) | - | - | - |
| `m_bAllowFadeInView` | [boolean](/cs2/api_reference/lua/base#boolean) | 3202 (0x0C82) | - | - | - |
| `m_clrRender` | [Color](/cs2/api_reference/mathlib/color#color-1) | 3232 (0x0CA0) | - | - | - |
| `m_vecRenderAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[EntityRenderAttribute\_t](/cs2/dumped_data/schema/client/EntityRenderAttribute_t)&gt; | 3240 (0x0CA8) | - | - | - |
| `m_bRenderToCubemaps` | [boolean](/cs2/api_reference/lua/base#boolean) | 3368 (0x0D28) | - | - | - |
| `m_bExpandRenderBoundsToIncludeCloth` | [boolean](/cs2/api_reference/lua/base#boolean) | 3369 (0x0D29) | - | - | - |
| `m_bNoInterpolate` | [boolean](/cs2/api_reference/lua/base#boolean) | 3370 (0x0D2A) | - | - | - |
| `m_Collision` | [CCollisionProperty](/cs2/dumped_data/schema/client/CCollisionProperty) | 3376 (0x0D30) | - | - | - |
| `m_Glow` | [CGlowProperty](/cs2/dumped_data/schema/client/CGlowProperty) | 3560 (0x0DE8) | - | - | - |
| `m_flGlowBackfaceMult` | [number](/cs2/api_reference/lua/base#number) | 3648 (0x0E40) | - | - | - |
| `m_fadeMinDist` | [number](/cs2/api_reference/lua/base#number) | 3652 (0x0E44) | - | - | - |
| `m_fadeMaxDist` | [number](/cs2/api_reference/lua/base#number) | 3656 (0x0E48) | - | - | - |
| `m_flFadeScale` | [number](/cs2/api_reference/lua/base#number) | 3660 (0x0E4C) | - | - | - |
| `m_flShadowStrength` | [number](/cs2/api_reference/lua/base#number) | 3664 (0x0E50) | - | - | - |
| `m_nObjectCulling` | [number](/cs2/api_reference/lua/base#number) | 3668 (0x0E54) | - | - | - |
| `m_nRequiredDecalRtEncoding` | [DecalRtEncoding\_t](/cs2/dumped_data/schema/scenesystem/DecalRtEncoding_t) | 3669 (0x0E55) | - | - | - |
| `m_bodyGroupTotalRequestCount` | [number](/cs2/api_reference/lua/base#number) | 3672 (0x0E58) | - | - | - |
| `m_bodyGroupRequests` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BaseModelEntity.BodyGroupRequest\_t](/cs2/dumped_data/schema/client/C_BaseModelEntity::BodyGroupRequest_t)&gt; | 3680 (0x0E60) | - | - | - |
| `m_bodyGroupChoices` | [value.View](/cs2/api_reference/engine/value#valueview) | 3896 (0x0F38) | - | - | - |
| `m_vecViewOffset` | [CNetworkViewOffsetVector](/cs2/dumped_data/schema/server/CNetworkViewOffsetVector) | 3936 (0x0F60) | - | - | - |
| `m_pClientAlphaProperty` | [CClientAlphaProperty](/cs2/dumped_data/schema/client/CClientAlphaProperty)? | 4160 (0x1040) | - | - | `MNotSaved` |
| `m_ClientOverrideTint` | [Color](/cs2/api_reference/mathlib/color#color-1) | 4168 (0x1048) | - | - | `MNotSaved` |
| `m_bUseClientOverrideTint` | [boolean](/cs2/api_reference/lua/base#boolean) | 4172 (0x104C) | - | - | `MNotSaved` |
| `m_bvDisabledHitGroups` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 1&gt; | 4232 (0x1088) | - | - | `MKV3TransferSaveOpsForField`: "GetHitgroupDisableListSaveRestoreOps" |

## Inherited Fields From CBaseAnimGraph

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_graphControllerManager` | [CAnimGraphControllerManager](/cs2/dumped_data/schema/server/CAnimGraphControllerManager) | 4248 (0x1098) | - | - | - |
| `m_pMainGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 4400 (0x1130) | - | - | - |
| `m_bInitiallyPopulateInterpHistory` | [boolean](/cs2/api_reference/lua/base#boolean) | 4408 (0x1138) | - | - | - |
| `m_bSuppressAnimEventSounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 4410 (0x113A) | - | - | - |
| `m_OnLayerCycleUpdated` | [value.View](/cs2/api_reference/engine/value#valueview) | 4416 (0x1140) | - | - | - |
| `m_OnExternalChoreoGraphChanged` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 4448 (0x1160) | - | - | - |
| `m_bAnimGraphUpdateEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 4480 (0x1180) | - | - | - |
| `m_bAnimationUpdateScheduled` | [boolean](/cs2/api_reference/lua/base#boolean) | 4481 (0x1181) | - | - | `MNotSaved` |
| `m_vecForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4484 (0x1184) | - | - | `MNotSaved` |
| `m_nForceBone` | [number](/cs2/api_reference/lua/base#number) | 4496 (0x1190) | - | - | `MNotSaved` |
| `m_pClientsideRagdoll` | [CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph)? | 4504 (0x1198) | - | - | `MNotSaved` |
| `m_bBuiltRagdoll` | [boolean](/cs2/api_reference/lua/base#boolean) | 4512 (0x11A0) | - | - | `MNotSaved` |
| `m_pRagdollControl` | [IPhysicsRagdollControl](/cs2/dumped_data/schema/vphysics2/IPhysicsRagdollControl)? | 4528 (0x11B0) | - | - | `MPhysPtr` |
| `m_RagdollPose` | [PhysicsRagdollPose\_t](/cs2/dumped_data/schema/client/PhysicsRagdollPose_t) | 4536 (0x11B8) | - | - | - |
| `m_bRagdollEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 4608 (0x1200) | - | - | - |
| `m_bRagdollClientSide` | [boolean](/cs2/api_reference/lua/base#boolean) | 4609 (0x1201) | - | - | `MNotSaved` |
| `m_bShouldUpdateTransformations` | [boolean](/cs2/api_reference/lua/base#boolean) | 4610 (0x1202) | - | - | - |
| `m_bHasAnimatedMaterialAttributes` | [boolean](/cs2/api_reference/lua/base#boolean) | 4624 (0x1210) | - | - | `MNotSaved` |

## Inherited Fields From C\_BaseCombatCharacter

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hMyWearables` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_EconWearable](/cs2/dumped_data/schema/client/C_EconWearable)&gt; | 4712 (0x1268) | - | - | `MNotSaved` |
| `m_leftFootAttachment` | [number](/cs2/api_reference/lua/base#number) | 4736 (0x1280) | - | - | `MNotSaved` |
| `m_rightFootAttachment` | [number](/cs2/api_reference/lua/base#number) | 4737 (0x1281) | - | - | `MNotSaved` |
| `m_nWaterWakeMode` | [C\_BaseCombatCharacter.WaterWakeMode\_t](/cs2/dumped_data/schema/client/C_BaseCombatCharacter::WaterWakeMode_t) | 4740 (0x1284) | - | - | `MNotSaved` |
| `m_flWaterWorldZ` | [number](/cs2/api_reference/lua/base#number) | 4744 (0x1288) | - | - | `MNotSaved` |
| `m_flWaterNextTraceTime` | [number](/cs2/api_reference/lua/base#number) | 4748 (0x128C) | - | - | `MNotSaved` |

## Inherited Fields From C\_BasePlayerPawn

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pWeaponServices` | [CPlayer\_WeaponServices](/cs2/dumped_data/schema/client/CPlayer_WeaponServices)? | 4848 (0x12F0) | - | - | - |
| `m_pItemServices` | [CPlayer\_ItemServices](/cs2/dumped_data/schema/client/CPlayer_ItemServices)? | 4856 (0x12F8) | - | - | - |
| `m_pAutoaimServices` | [CPlayer\_AutoaimServices](/cs2/dumped_data/schema/client/CPlayer_AutoaimServices)? | 4864 (0x1300) | - | - | - |
| `m_pObserverServices` | [CPlayer\_ObserverServices](/cs2/dumped_data/schema/client/CPlayer_ObserverServices)? | 4872 (0x1308) | - | - | - |
| `m_pWaterServices` | [CPlayer\_WaterServices](/cs2/dumped_data/schema/client/CPlayer_WaterServices)? | 4880 (0x1310) | - | - | - |
| `m_pUseServices` | [CPlayer\_UseServices](/cs2/dumped_data/schema/client/CPlayer_UseServices)? | 4888 (0x1318) | - | - | - |
| `m_pFlashlightServices` | [CPlayer\_FlashlightServices](/cs2/dumped_data/schema/client/CPlayer_FlashlightServices)? | 4896 (0x1320) | - | - | - |
| `m_pCameraServices` | [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices)? | 4904 (0x1328) | - | - | - |
| `m_pMovementServices` | [CPlayer\_MovementServices](/cs2/dumped_data/schema/client/CPlayer_MovementServices)? | 4912 (0x1330) | - | - | - |
| `m_ServerViewAngleChanges` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ViewAngleServerChange\_t](/cs2/dumped_data/schema/client/ViewAngleServerChange_t)&gt; | 4928 (0x1340) | - | - | `MNotSaved` |
| `v_angle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 5032 (0x13A8) | - | - | - |
| `v_anglePrevious` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 5044 (0x13B4) | - | - | - |
| `m_iHideHUD` | [number](/cs2/api_reference/lua/base#number) | 5056 (0x13C0) | - | - | - |
| `m_skybox3d` | [sky3dparams\_t](/cs2/dumped_data/schema/client/sky3dparams_t) | 5064 (0x13C8) | - | - | - |
| `m_flDeathTime` | [number](/cs2/api_reference/lua/base#number) | 5208 (0x1458) | - | - | - |
| `m_vecPredictionError` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5216 (0x1460) | - | - | `MNotSaved` |
| `m_flPredictionErrorTime` | [number](/cs2/api_reference/lua/base#number) | 5228 (0x146C) | - | - | `MNotSaved` |
| `m_vecLastCameraSetupLocalOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5260 (0x148C) | - | - | `MNotSaved` |
| `m_flLastCameraSetupTime` | [number](/cs2/api_reference/lua/base#number) | 5272 (0x1498) | - | - | `MNotSaved` |
| `m_flFOVSensitivityAdjust` | [number](/cs2/api_reference/lua/base#number) | 5276 (0x149C) | - | - | `MNotSaved` |
| `m_flMouseSensitivity` | [number](/cs2/api_reference/lua/base#number) | 5280 (0x14A0) | - | - | `MNotSaved` |
| `m_vOldOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5284 (0x14A4) | - | - | `MNotSaved` |
| `m_flOldSimulationTime` | [number](/cs2/api_reference/lua/base#number) | 5296 (0x14B0) | - | - | `MNotSaved` |
| `m_nLastExecutedCommandNumber` | [number](/cs2/api_reference/lua/base#number) | 5300 (0x14B4) | - | - | `MNotSaved` |
| `m_nLastExecutedCommandTick` | [number](/cs2/api_reference/lua/base#number) | 5304 (0x14B8) | - | - | `MNotSaved` |
| `m_hController` | [CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController)? | 5308 (0x14BC) | - | - | - |
| `m_hDefaultController` | [CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController)? | 5312 (0x14C0) | - | - | - |
| `m_bIsSwappingToPredictableController` | [boolean](/cs2/api_reference/lua/base#boolean) | 5316 (0x14C4) | - | - | `MNotSaved` |

## Inherited Fields From C\_CSPlayerPawnBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pPingServices` | [CCSPlayer\_PingServices](/cs2/dumped_data/schema/client/CCSPlayer_PingServices)? | 5336 (0x14D8) | - | - | - |
| `m_previousPlayerState` | [CSPlayerState](/cs2/dumped_data/schema/server/CSPlayerState) | 5344 (0x14E0) | - | - | - |
| `m_iPlayerState` | [CSPlayerState](/cs2/dumped_data/schema/server/CSPlayerState) | 5348 (0x14E4) | - | - | - |
| `m_bHasMovedSinceSpawn` | [boolean](/cs2/api_reference/lua/base#boolean) | 5352 (0x14E8) | - | - | - |
| `m_flLastSpawnTimeIndex` | [number](/cs2/api_reference/lua/base#number) | 5356 (0x14EC) | - | - | - |
| `m_iProgressBarDuration` | [number](/cs2/api_reference/lua/base#number) | 5360 (0x14F0) | - | - | - |
| `m_flProgressBarStartTime` | [number](/cs2/api_reference/lua/base#number) | 5364 (0x14F4) | - | - | - |
| `m_flClientDeathTime` | [number](/cs2/api_reference/lua/base#number) | 5368 (0x14F8) | - | - | - |
| `m_flFlashBangTime` | [number](/cs2/api_reference/lua/base#number) | 5372 (0x14FC) | - | - | - |
| `m_flFlashScreenshotAlpha` | [number](/cs2/api_reference/lua/base#number) | 5376 (0x1500) | - | - | - |
| `m_flFlashOverlayAlpha` | [number](/cs2/api_reference/lua/base#number) | 5380 (0x1504) | - | - | - |
| `m_bFlashBuildUp` | [boolean](/cs2/api_reference/lua/base#boolean) | 5384 (0x1508) | - | - | - |
| `m_bFlashDspHasBeenCleared` | [boolean](/cs2/api_reference/lua/base#boolean) | 5385 (0x1509) | - | - | - |
| `m_bFlashScreenshotHasBeenGrabbed` | [boolean](/cs2/api_reference/lua/base#boolean) | 5386 (0x150A) | - | - | - |
| `m_flFlashMaxAlpha` | [number](/cs2/api_reference/lua/base#number) | 5388 (0x150C) | - | - | - |
| `m_flFlashDuration` | [number](/cs2/api_reference/lua/base#number) | 5392 (0x1510) | - | - | - |
| `m_flClientHealthFadeChangeTimestamp` | [number](/cs2/api_reference/lua/base#number) | 5396 (0x1514) | - | - | - |
| `m_nClientHealthFadeParityValue` | [number](/cs2/api_reference/lua/base#number) | 5400 (0x1518) | - | - | - |
| `m_fNextThinkPushAway` | [number](/cs2/api_reference/lua/base#number) | 5404 (0x151C) | - | - | - |
| `m_flCurrentMusicStartTime` | [number](/cs2/api_reference/lua/base#number) | 5412 (0x1524) | - | - | - |
| `m_flMusicRoundStartTime` | [number](/cs2/api_reference/lua/base#number) | 5416 (0x1528) | - | - | - |
| `m_bDeferStartMusicOnWarmup` | [boolean](/cs2/api_reference/lua/base#boolean) | 5420 (0x152C) | - | - | - |
| `m_flLastSmokeOverlayAlpha` | [number](/cs2/api_reference/lua/base#number) | 5424 (0x1530) | - | - | - |
| `m_flLastSmokeAge` | [number](/cs2/api_reference/lua/base#number) | 5428 (0x1534) | - | - | - |
| `m_vLastSmokeOverlayColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5432 (0x1538) | - | - | - |
| `m_hOriginalController` | [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController)? | 5472 (0x1560) | - | - | - |

## Inherited Fields From C\_CSPlayerPawn

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pWeaponServices` | [CCSPlayer\_WeaponServices](/cs2/dumped_data/schema/client/CCSPlayer_WeaponServices)? | 4848 (0x12F0) | - | - | `Overrides`: "client.C\_BasePlayerPawn" |
| `m_pItemServices` | [CCSPlayer\_ItemServices](/cs2/dumped_data/schema/client/CCSPlayer_ItemServices)? | 4856 (0x12F8) | - | - | `Overrides`: "client.C\_BasePlayerPawn" |
| `m_pWaterServices` | [CCSPlayer\_WaterServices](/cs2/dumped_data/schema/client/CCSPlayer_WaterServices)? | 4880 (0x1310) | - | - | `Overrides`: "client.C\_BasePlayerPawn" |
| `m_pUseServices` | [CCSPlayer\_UseServices](/cs2/dumped_data/schema/client/CCSPlayer_UseServices)? | 4888 (0x1318) | - | - | `Overrides`: "client.C\_BasePlayerPawn" |
| `m_pCameraServices` | [CCSPlayer\_CameraServices](/cs2/dumped_data/schema/client/CCSPlayer_CameraServices)? | 4904 (0x1328) | - | - | - |
| `m_pMovementServices` | [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/client/CCSPlayer_MovementServices)? | 4912 (0x1330) | - | - | `Overrides`: "client.C\_BasePlayerPawn" |
| `m_pBulletServices` | [CCSPlayer\_BulletServices](/cs2/dumped_data/schema/client/CCSPlayer_BulletServices)? | 5488 (0x1570) | - | - | - |
| `m_pHostageServices` | [CCSPlayer\_HostageServices](/cs2/dumped_data/schema/client/CCSPlayer_HostageServices)? | 5496 (0x1578) | - | - | - |
| `m_pBuyServices` | [CCSPlayer\_BuyServices](/cs2/dumped_data/schema/client/CCSPlayer_BuyServices)? | 5504 (0x1580) | - | - | - |
| `m_pGlowServices` | [CCSPlayer\_GlowServices](/cs2/dumped_data/schema/client/CCSPlayer_GlowServices)? | 5512 (0x1588) | - | - | - |
| `m_pActionTrackingServices` | [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayer_ActionTrackingServices)? | 5520 (0x1590) | - | - | - |
| `m_pAimPunchServices` | [CCSPlayer\_AimPunchServices](/cs2/dumped_data/schema/client/CCSPlayer_AimPunchServices)? | 5528 (0x1598) | - | - | - |
| `m_pDamageReactServices` | [CCSPlayer\_DamageReactServices](/cs2/dumped_data/schema/client/CCSPlayer_DamageReactServices)? | 5536 (0x15A0) | - | - | - |
| `m_flHealthShotBoostExpirationTime` | [number](/cs2/api_reference/lua/base#number) | 5544 (0x15A8) | - | - | - |
| `m_flLastFiredWeaponTime` | [number](/cs2/api_reference/lua/base#number) | 5548 (0x15AC) | - | - | - |
| `m_bHasFemaleVoice` | [boolean](/cs2/api_reference/lua/base#boolean) | 5552 (0x15B0) | - | - | - |
| `m_flLandingTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 5556 (0x15B4) | - | - | - |
| `m_flOldFallVelocity` | [number](/cs2/api_reference/lua/base#number) | 5560 (0x15B8) | - | - | - |
| `m_szLastPlaceName` | [string](/cs2/api_reference/lua/base#string) | 5564 (0x15BC) | - | - | - |
| `m_bPrevDefuser` | [boolean](/cs2/api_reference/lua/base#boolean) | 5582 (0x15CE) | - | - | - |
| `m_bPrevHelmet` | [boolean](/cs2/api_reference/lua/base#boolean) | 5583 (0x15CF) | - | - | - |
| `m_nPrevArmorVal` | [number](/cs2/api_reference/lua/base#number) | 5584 (0x15D0) | - | - | - |
| `m_nPrevGrenadeAmmoCount` | [number](/cs2/api_reference/lua/base#number) | 5588 (0x15D4) | - | - | - |
| `m_unPreviousWeaponHash` | [number](/cs2/api_reference/lua/base#number) | 5592 (0x15D8) | - | - | - |
| `m_unWeaponHash` | [number](/cs2/api_reference/lua/base#number) | 5596 (0x15DC) | - | - | - |
| `m_bInBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 5600 (0x15E0) | - | - | - |
| `m_bPreviouslyInBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 5601 (0x15E1) | - | - | - |
| `m_bInLanding` | [boolean](/cs2/api_reference/lua/base#boolean) | 5602 (0x15E2) | - | - | - |
| `m_flLandingStartTime` | [number](/cs2/api_reference/lua/base#number) | 5604 (0x15E4) | - | - | - |
| `m_bInHostageRescueZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 5608 (0x15E8) | - | - | - |
| `m_bInBombZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 5609 (0x15E9) | - | - | - |
| `m_bIsBuyMenuOpen` | [boolean](/cs2/api_reference/lua/base#boolean) | 5610 (0x15EA) | - | - | - |
| `m_flTimeOfLastInjury` | [number](/cs2/api_reference/lua/base#number) | 5612 (0x15EC) | - | - | - |
| `m_flNextSprayDecalTime` | [number](/cs2/api_reference/lua/base#number) | 5616 (0x15F0) | - | - | - |
| `m_iRetakesOffering` | [number](/cs2/api_reference/lua/base#number) | 6024 (0x1788) | - | - | - |
| `m_iRetakesOfferingCard` | [number](/cs2/api_reference/lua/base#number) | 6028 (0x178C) | - | - | - |
| `m_bRetakesHasDefuseKit` | [boolean](/cs2/api_reference/lua/base#boolean) | 6032 (0x1790) | - | - | - |
| `m_bRetakesMVPLastRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 6033 (0x1791) | - | - | - |
| `m_iRetakesMVPBoostItem` | [number](/cs2/api_reference/lua/base#number) | 6036 (0x1794) | - | - | - |
| `m_RetakesMVPBoostExtraUtility` | [loadout\_slot\_t](/cs2/dumped_data/schema/server/loadout_slot_t) | 6040 (0x1798) | - | - | - |
| `m_bNeedToReApplyGloves` | [boolean](/cs2/api_reference/lua/base#boolean) | 6045 (0x179D) | - | - | - |
| `m_EconGloves` | [C\_EconItemView](/cs2/dumped_data/schema/client/C_EconItemView) | 6048 (0x17A0) | - | - | - |
| `m_nEconGlovesChanged` | [number](/cs2/api_reference/lua/base#number) | 7504 (0x1D50) | - | - | - |
| `m_bMustSyncRagdollState` | [boolean](/cs2/api_reference/lua/base#boolean) | 7505 (0x1D51) | - | - | - |
| `m_nRagdollDamageBone` | [number](/cs2/api_reference/lua/base#number) | 7508 (0x1D54) | - | - | - |
| `m_vRagdollDamageForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 7512 (0x1D58) | - | - | - |
| `m_szRagdollDamageWeaponName` | [string](/cs2/api_reference/lua/base#string) | 7524 (0x1D64) | - | - | - |
| `m_bRagdollDamageHeadshot` | [boolean](/cs2/api_reference/lua/base#boolean) | 7588 (0x1DA4) | - | - | - |
| `m_vRagdollServerOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 7592 (0x1DA8) | - | - | - |
| `m_lastLandTime` | [number](/cs2/api_reference/lua/base#number) | 7604 (0x1DB4) | - | - | - |
| `m_bOnGroundLastTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 7608 (0x1DB8) | - | - | - |
| `m_hHudModelArms` | [C\_CS2HudModelArms](/cs2/dumped_data/schema/client/C_CS2HudModelArms)? | 7640 (0x1DD8) | - | - | - |
| `m_qDeathEyeAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 7644 (0x1DDC) | - | - | - |
| `m_bLeftHanded` | [boolean](/cs2/api_reference/lua/base#boolean) | 7656 (0x1DE8) | - | - | - |
| `m_fSwitchedHandednessTime` | [number](/cs2/api_reference/lua/base#number) | 7660 (0x1DEC) | - | - | - |
| `m_flViewmodelOffsetX` | [number](/cs2/api_reference/lua/base#number) | 7664 (0x1DF0) | - | - | - |
| `m_flViewmodelOffsetY` | [number](/cs2/api_reference/lua/base#number) | 7668 (0x1DF4) | - | - | - |
| `m_flViewmodelOffsetZ` | [number](/cs2/api_reference/lua/base#number) | 7672 (0x1DF8) | - | - | - |
| `m_flViewmodelFOV` | [number](/cs2/api_reference/lua/base#number) | 7676 (0x1DFC) | - | - | - |
| `m_vecPlayerPatchEconIndices` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 5&gt; | 7680 (0x1E00) | - | - | - |
| `m_GunGameImmunityColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 7752 (0x1E48) | - | - | - |
| `m_vecBulletHitModels` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BulletHitModel](/cs2/dumped_data/schema/client/C_BulletHitModel)&gt; | 7832 (0x1E98) | - | - | - |
| `m_bIsWalking` | [boolean](/cs2/api_reference/lua/base#boolean) | 7856 (0x1EB0) | - | - | - |
| `m_entitySpottedState` | [EntitySpottedState\_t](/cs2/dumped_data/schema/client/EntitySpottedState_t) | 7864 (0x1EB8) | - | - | - |
| `m_bIsScoped` | [boolean](/cs2/api_reference/lua/base#boolean) | 7888 (0x1ED0) | - | - | - |
| `m_bResumeZoom` | [boolean](/cs2/api_reference/lua/base#boolean) | 7889 (0x1ED1) | - | - | - |
| `m_bIsDefusing` | [boolean](/cs2/api_reference/lua/base#boolean) | 7890 (0x1ED2) | - | - | - |
| `m_bIsGrabbingHostage` | [boolean](/cs2/api_reference/lua/base#boolean) | 7891 (0x1ED3) | - | - | - |
| `m_iBlockingUseActionInProgress` | [CSPlayerBlockingUseAction\_t](/cs2/dumped_data/schema/server/CSPlayerBlockingUseAction_t) | 7892 (0x1ED4) | - | - | - |
| `m_flEmitSoundTime` | [number](/cs2/api_reference/lua/base#number) | 7896 (0x1ED8) | - | - | - |
| `m_flEmitSoundTime_Client` | [number](/cs2/api_reference/lua/base#number) | 7900 (0x1EDC) | - | - | - |
| `m_bInNoDefuseArea` | [boolean](/cs2/api_reference/lua/base#boolean) | 7904 (0x1EE0) | - | - | - |
| `m_nWhichBombZone` | [number](/cs2/api_reference/lua/base#number) | 7908 (0x1EE4) | - | - | - |
| `m_iShotsFired` | [number](/cs2/api_reference/lua/base#number) | 7912 (0x1EE8) | - | - | - |
| `m_flFlinchStack` | [number](/cs2/api_reference/lua/base#number) | 7916 (0x1EEC) | - | - | - |
| `m_flVelocityModifier` | [number](/cs2/api_reference/lua/base#number) | 7920 (0x1EF0) | - | - | - |
| `m_bWaitForNoAttack` | [boolean](/cs2/api_reference/lua/base#boolean) | 7924 (0x1EF4) | - | - | - |
| `m_ignoreLadderJumpTime` | [number](/cs2/api_reference/lua/base#number) | 7928 (0x1EF8) | - | - | - |
| `m_bKilledByHeadshot` | [boolean](/cs2/api_reference/lua/base#boolean) | 7933 (0x1EFD) | - | - | - |
| `m_ArmorValue` | [number](/cs2/api_reference/lua/base#number) | 7936 (0x1F00) | - | - | - |
| `m_unCurrentEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 7940 (0x1F04) | - | - | - |
| `m_unRoundStartEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 7942 (0x1F06) | - | - | - |
| `m_unFreezetimeEndEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 7944 (0x1F08) | - | - | - |
| `m_nLastKillerIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 7948 (0x1F0C) | - | - | - |
| `m_bOldIsScoped` | [boolean](/cs2/api_reference/lua/base#boolean) | 7952 (0x1F10) | - | - | - |
| `m_bHasDeathInfo` | [boolean](/cs2/api_reference/lua/base#boolean) | 7953 (0x1F11) | - | - | - |
| `m_flDeathInfoTime` | [number](/cs2/api_reference/lua/base#number) | 7956 (0x1F14) | - | - | - |
| `m_vecDeathInfoOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 7960 (0x1F18) | - | - | - |
| `m_grenadeParameterStashTime` | [number](/cs2/api_reference/lua/base#number) | 8016 (0x1F50) | - | - | - |
| `m_bGrenadeParametersStashed` | [boolean](/cs2/api_reference/lua/base#boolean) | 8020 (0x1F54) | - | - | - |
| `m_angStashedShootAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 8024 (0x1F58) | - | - | - |
| `m_vecStashedGrenadeThrowPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8036 (0x1F64) | - | - | - |
| `m_vecStashedGrenadeThrowPawnCenter` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8048 (0x1F70) | - | - | - |
| `m_vecStashedVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8060 (0x1F7C) | - | - | - |
| `m_flInterpolatedInaccuracy` | [number](/cs2/api_reference/lua/base#number) | 8072 (0x1F88) | - | - | - |
| `m_bShouldAutobuyDMWeapons` | [boolean](/cs2/api_reference/lua/base#boolean) | 13616 (0x3530) | - | - | - |
| `m_fImmuneToGunGameDamageTime` | [number](/cs2/api_reference/lua/base#number) | 13620 (0x3534) | - | - | - |
| `m_bGunGameImmunity` | [boolean](/cs2/api_reference/lua/base#boolean) | 13624 (0x3538) | - | - | - |
| `m_fImmuneToGunGameDamageTimeLast` | [number](/cs2/api_reference/lua/base#number) | 13628 (0x353C) | - | - | - |
| `m_flBigHeadScale` | [number](/cs2/api_reference/lua/base#number) | 13632 (0x3540) | - | - | - |
| `m_fMolotovDamageTime` | [number](/cs2/api_reference/lua/base#number) | 13636 (0x3544) | - | - | - |
| `m_nPlayerInfernoBodyFx` | [number](/cs2/api_reference/lua/base#number) | 13752 (0x35B8) | - | - | - |
| `m_angEyeAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 13872 (0x3630) | - | - | - |
| `m_arrOldEyeAnglesTimes` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 14016 (0x36C0) | - | - | - |
| `m_arrOldEyeAngles` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[QAngle](/cs2/api_reference/mathlib/angle#qangle), 4&gt; | 14032 (0x36D0) | - | - | - |
| `m_angEyeAnglesVelocity` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 14080 (0x3700) | - | - | - |
| `m_iIDEntIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 14092 (0x370C) | - | - | - |
| `m_delayTargetIDTimer` | [CountdownTimer](/cs2/dumped_data/schema/client/CountdownTimer) | 14096 (0x3710) | - | - | - |
| `m_iTargetItemEntIdx` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 14120 (0x3728) | - | - | - |
| `m_iOldIDEntIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 14124 (0x372C) | - | - | - |
| `m_holdTargetIDTimer` | [CountdownTimer](/cs2/dumped_data/schema/client/CountdownTimer) | 14128 (0x3730) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSGO\_PreviewPlayerAlias\_csgo\_player\_previewmodel](/cs2/dumped_data/schema/client/C_CSGO_PreviewPlayerAlias_csgo_player_previewmodel) | - | client | class |
| [C\_CSGO\_TeamPreviewModel](/cs2/dumped_data/schema/client/C_CSGO_TeamPreviewModel) | - | client | class |

