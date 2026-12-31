> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_CSWeaponBaseGun"
navbar: dynamic
asidebar: hide
---
# C\_CSWeaponBaseGun

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `8080 (0x1F90)`
- Size bytes: `8080`
- Parent: `C_CSWeaponBase`
- Inherited fields: `234`
- Product: Counter-Strike 2

## Inheritance

- [C\_CSWeaponBase](/cs2/dumped_data/schema/client/C_CSWeaponBase) (class)
- [C\_BasePlayerWeapon](/cs2/dumped_data/schema/client/C_BasePlayerWeapon) (class)
- [C\_EconEntity](/cs2/dumped_data/schema/client/C_EconEntity) (class)
- [CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph) (class)
- [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) (class)
- [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)
- [IHasAttributes](/cs2/dumped_data/schema/server/IHasAttributes) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_zoomLevel` | [number](/cs2/api_reference/lua/base#number) | 8032 (0x1F60) | - | - | - |
| `m_iBurstShotsRemaining` | [number](/cs2/api_reference/lua/base#number) | 8036 (0x1F64) | - | - | - |
| `m_iSilencerBodygroup` | [number](/cs2/api_reference/lua/base#number) | 8040 (0x1F68) | - | - | - |
| `m_silencedModelIndex` | [number](/cs2/api_reference/lua/base#number) | 8056 (0x1F78) | - | - | - |
| `m_inPrecache` | [boolean](/cs2/api_reference/lua/base#boolean) | 8060 (0x1F7C) | - | - | - |
| `m_bNeedsBoltAction` | [boolean](/cs2/api_reference/lua/base#boolean) | 8061 (0x1F7D) | - | - | - |
| `m_nRevolverCylinderIdx` | [number](/cs2/api_reference/lua/base#number) | 8064 (0x1F80) | - | - | - |

## Inherited Fields From IHasAttributes

No fields.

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

## Inherited Fields From C\_EconEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flFlexDelayTime` | [number](/cs2/api_reference/lua/base#number) | 4728 (0x1278) | - | - | - |
| `m_flFlexDelayedWeight` | [number](/cs2/api_reference/lua/base#number)? | 4736 (0x1280) | - | - | - |
| `m_bAttributesInitialized` | [boolean](/cs2/api_reference/lua/base#boolean) | 4744 (0x1288) | - | - | - |
| `m_AttributeManager` | [C\_AttributeContainer](/cs2/dumped_data/schema/client/C_AttributeContainer) | 4752 (0x1290) | - | - | - |
| `m_OriginalOwnerXuidLow` | [number](/cs2/api_reference/lua/base#number) | 6304 (0x18A0) | - | - | - |
| `m_OriginalOwnerXuidHigh` | [number](/cs2/api_reference/lua/base#number) | 6308 (0x18A4) | - | - | - |
| `m_nFallbackPaintKit` | [number](/cs2/api_reference/lua/base#number) | 6312 (0x18A8) | - | - | - |
| `m_nFallbackSeed` | [number](/cs2/api_reference/lua/base#number) | 6316 (0x18AC) | - | - | - |
| `m_flFallbackWear` | [number](/cs2/api_reference/lua/base#number) | 6320 (0x18B0) | - | - | - |
| `m_nFallbackStatTrak` | [number](/cs2/api_reference/lua/base#number) | 6324 (0x18B4) | - | - | - |
| `m_bClientside` | [boolean](/cs2/api_reference/lua/base#boolean) | 6328 (0x18B8) | - | - | - |
| `m_bParticleSystemsCreated` | [boolean](/cs2/api_reference/lua/base#boolean) | 6329 (0x18B9) | - | - | - |
| `m_vecAttachedParticles` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 6336 (0x18C0) | - | - | - |
| `m_hViewmodelAttachment` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 6360 (0x18D8) | - | - | - |
| `m_iOldTeam` | [number](/cs2/api_reference/lua/base#number) | 6364 (0x18DC) | - | - | - |
| `m_bAttachmentDirty` | [boolean](/cs2/api_reference/lua/base#boolean) | 6368 (0x18E0) | - | - | - |
| `m_nUnloadedModelIndex` | [number](/cs2/api_reference/lua/base#number) | 6372 (0x18E4) | - | - | - |
| `m_iNumOwnerValidationRetries` | [number](/cs2/api_reference/lua/base#number) | 6376 (0x18E8) | - | - | - |
| `m_hOldProvidee` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 6392 (0x18F8) | - | - | - |
| `m_vecAttachedModels` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_EconEntity.AttachedModelData\_t](/cs2/dumped_data/schema/client/C_EconEntity::AttachedModelData_t)&gt; | 6400 (0x1900) | - | - | - |

## Inherited Fields From C\_BasePlayerWeapon

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNextPrimaryAttackTick` | [number](/cs2/api_reference/lua/base#number) | 6424 (0x1918) | - | - | - |
| `m_flNextPrimaryAttackTickRatio` | [number](/cs2/api_reference/lua/base#number) | 6428 (0x191C) | - | - | - |
| `m_nNextSecondaryAttackTick` | [number](/cs2/api_reference/lua/base#number) | 6432 (0x1920) | - | - | - |
| `m_flNextSecondaryAttackTickRatio` | [number](/cs2/api_reference/lua/base#number) | 6436 (0x1924) | - | - | - |
| `m_iClip1` | [number](/cs2/api_reference/lua/base#number) | 6440 (0x1928) | - | - | - |
| `m_iClip2` | [number](/cs2/api_reference/lua/base#number) | 6444 (0x192C) | - | - | - |
| `m_pReserveAmmo` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 6448 (0x1930) | - | - | - |

## Inherited Fields From C\_CSWeaponBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iWeaponGameplayAnimState` | [WeaponGameplayAnimState](/cs2/dumped_data/schema/server/WeaponGameplayAnimState) | 6632 (0x19E8) | - | - | - |
| `m_flWeaponGameplayAnimStateTimestamp` | [number](/cs2/api_reference/lua/base#number) | 6636 (0x19EC) | - | - | - |
| `m_flInspectCancelCompleteTime` | [number](/cs2/api_reference/lua/base#number) | 6640 (0x19F0) | - | - | - |
| `m_bInspectPending` | [boolean](/cs2/api_reference/lua/base#boolean) | 6644 (0x19F4) | - | - | - |
| `m_bInspectShouldLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 6645 (0x19F5) | - | - | - |
| `m_nLastEmptySoundCmdNum` | [number](/cs2/api_reference/lua/base#number) | 6688 (0x1A20) | - | - | - |
| `m_bFireOnEmpty` | [boolean](/cs2/api_reference/lua/base#boolean) | 6692 (0x1A24) | - | - | - |
| `m_OnPlayerPickup` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 6696 (0x1A28) | - | - | - |
| `m_weaponMode` | [CSWeaponMode](/cs2/dumped_data/schema/server/CSWeaponMode) | 6720 (0x1A40) | - | - | - |
| `m_flTurningInaccuracyDelta` | [number](/cs2/api_reference/lua/base#number) | 6724 (0x1A44) | - | - | - |
| `m_vecTurningInaccuracyEyeDirLast` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 6728 (0x1A48) | - | - | - |
| `m_flTurningInaccuracy` | [number](/cs2/api_reference/lua/base#number) | 6740 (0x1A54) | - | - | - |
| `m_fAccuracyPenalty` | [number](/cs2/api_reference/lua/base#number) | 6744 (0x1A58) | - | - | - |
| `m_flLastAccuracyUpdateTime` | [number](/cs2/api_reference/lua/base#number) | 6748 (0x1A5C) | - | - | - |
| `m_fAccuracySmoothedForZoom` | [number](/cs2/api_reference/lua/base#number) | 6752 (0x1A60) | - | - | - |
| `m_iRecoilIndex` | [number](/cs2/api_reference/lua/base#number) | 6756 (0x1A64) | - | - | - |
| `m_flRecoilIndex` | [number](/cs2/api_reference/lua/base#number) | 6760 (0x1A68) | - | - | - |
| `m_bBurstMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 6764 (0x1A6C) | - | - | - |
| `m_flLastBurstModeChangeTime` | [number](/cs2/api_reference/lua/base#number) | 6768 (0x1A70) | - | - | - |
| `m_nPostponeFireReadyTicks` | [number](/cs2/api_reference/lua/base#number) | 6772 (0x1A74) | - | - | - |
| `m_flPostponeFireReadyFrac` | [number](/cs2/api_reference/lua/base#number) | 6776 (0x1A78) | - | - | - |
| `m_bInReload` | [boolean](/cs2/api_reference/lua/base#boolean) | 6780 (0x1A7C) | - | - | - |
| `m_nDeployTick` | [number](/cs2/api_reference/lua/base#number) | 6784 (0x1A80) | - | - | - |
| `m_flAttackHoldStartTime` | [number](/cs2/api_reference/lua/base#number) | 6788 (0x1A84) | - | - | - |
| `m_flDroppedAtTime` | [number](/cs2/api_reference/lua/base#number) | 6792 (0x1A88) | - | - | - |
| `m_bIsHauledBack` | [boolean](/cs2/api_reference/lua/base#boolean) | 6800 (0x1A90) | - | - | - |
| `m_bSilencerOn` | [boolean](/cs2/api_reference/lua/base#boolean) | 6801 (0x1A91) | - | - | - |
| `m_flTimeSilencerSwitchComplete` | [number](/cs2/api_reference/lua/base#number) | 6804 (0x1A94) | - | - | - |
| `m_bIsInStealthReload` | [boolean](/cs2/api_reference/lua/base#boolean) | 6808 (0x1A98) | - | - | - |
| `m_bInSilentReloadSection` | [boolean](/cs2/api_reference/lua/base#boolean) | 6809 (0x1A99) | - | - | - |
| `m_flStealthReloadHoldStartTime` | [number](/cs2/api_reference/lua/base#number) | 6812 (0x1A9C) | - | - | - |
| `m_bReloadHeldSinceStart` | [boolean](/cs2/api_reference/lua/base#boolean) | 6816 (0x1AA0) | - | - | - |
| `m_flWeaponActionPlaybackRate` | [number](/cs2/api_reference/lua/base#number) | 6820 (0x1AA4) | - | - | - |
| `m_iOriginalTeamNumber` | [number](/cs2/api_reference/lua/base#number) | 6824 (0x1AA8) | - | - | - |
| `m_iMostRecentTeamNumber` | [number](/cs2/api_reference/lua/base#number) | 6828 (0x1AAC) | - | - | - |
| `m_bDroppedNearBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 6832 (0x1AB0) | - | - | - |
| `m_flNextAttackRenderTimeOffset` | [number](/cs2/api_reference/lua/base#number) | 6836 (0x1AB4) | - | - | - |
| `m_bClearWeaponIdentifyingUGC` | [boolean](/cs2/api_reference/lua/base#boolean) | 7008 (0x1B60) | - | - | - |
| `m_bVisualsDataSet` | [boolean](/cs2/api_reference/lua/base#boolean) | 7009 (0x1B61) | - | - | - |
| `m_bUIWeapon` | [boolean](/cs2/api_reference/lua/base#boolean) | 7010 (0x1B62) | - | - | - |
| `m_nCustomEconReloadEventId` | [number](/cs2/api_reference/lua/base#number) | 7012 (0x1B64) | - | - | - |
| `m_bCanBePickedUp` | [boolean](/cs2/api_reference/lua/base#boolean) | 7024 (0x1B70) | - | - | - |
| `m_nextPrevOwnerUseTime` | [number](/cs2/api_reference/lua/base#number) | 7028 (0x1B74) | - | - | - |
| `m_hPrevOwner` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 7032 (0x1B78) | - | - | - |
| `m_nDropTick` | [number](/cs2/api_reference/lua/base#number) | 7036 (0x1B7C) | - | - | - |
| `m_bWasActiveWeaponWhenDropped` | [boolean](/cs2/api_reference/lua/base#boolean) | 7040 (0x1B80) | - | - | - |
| `m_donated` | [boolean](/cs2/api_reference/lua/base#boolean) | 7076 (0x1BA4) | - | - | - |
| `m_fLastShotTime` | [number](/cs2/api_reference/lua/base#number) | 7080 (0x1BA8) | - | - | - |
| `m_bWasOwnedByCT` | [boolean](/cs2/api_reference/lua/base#boolean) | 7084 (0x1BAC) | - | - | - |
| `m_bWasOwnedByTerrorist` | [boolean](/cs2/api_reference/lua/base#boolean) | 7085 (0x1BAD) | - | - | - |
| `m_flNextClientFireBulletTime` | [number](/cs2/api_reference/lua/base#number) | 7088 (0x1BB0) | - | - | - |
| `m_flNextClientFireBulletTime_Repredict` | [number](/cs2/api_reference/lua/base#number) | 7092 (0x1BB4) | - | - | - |
| `m_IronSightController` | [C\_IronSightController](/cs2/dumped_data/schema/client/C_IronSightController) | 7184 (0x1C10) | - | - | - |
| `m_iIronSightMode` | [number](/cs2/api_reference/lua/base#number) | 7360 (0x1CC0) | - | - | - |
| `m_flLastLOSTraceFailureTime` | [number](/cs2/api_reference/lua/base#number) | 7480 (0x1D38) | - | - | - |
| `m_flWatTickOffset` | [number](/cs2/api_reference/lua/base#number) | 7576 (0x1D98) | - | - | - |
| `m_flLastShakeTime` | [number](/cs2/api_reference/lua/base#number) | 7596 (0x1DAC) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_AK47](/cs2/dumped_data/schema/client/C_AK47) | - | client | class |
| [C\_DEagle](/cs2/dumped_data/schema/client/C_DEagle) | - | client | class |
| [C\_WeaponAug](/cs2/dumped_data/schema/client/C_WeaponAug) | - | client | class |
| [C\_WeaponAWP](/cs2/dumped_data/schema/client/C_WeaponAWP) | - | client | class |
| [C\_WeaponBizon](/cs2/dumped_data/schema/client/C_WeaponBizon) | - | client | class |
| [C\_WeaponCZ75a](/cs2/dumped_data/schema/client/C_WeaponCZ75a) | - | client | class |
| [C\_WeaponElite](/cs2/dumped_data/schema/client/C_WeaponElite) | - | client | class |
| [C\_WeaponFamas](/cs2/dumped_data/schema/client/C_WeaponFamas) | - | client | class |
| [C\_WeaponFiveSeven](/cs2/dumped_data/schema/client/C_WeaponFiveSeven) | - | client | class |
| [C\_WeaponG3SG1](/cs2/dumped_data/schema/client/C_WeaponG3SG1) | - | client | class |
| [C\_WeaponGalilAR](/cs2/dumped_data/schema/client/C_WeaponGalilAR) | - | client | class |
| [C\_WeaponGlock](/cs2/dumped_data/schema/client/C_WeaponGlock) | - | client | class |
| [C\_WeaponHKP2000](/cs2/dumped_data/schema/client/C_WeaponHKP2000) | - | client | class |
| [C\_WeaponM249](/cs2/dumped_data/schema/client/C_WeaponM249) | - | client | class |
| [C\_WeaponM4A1](/cs2/dumped_data/schema/client/C_WeaponM4A1) | - | client | class |
| [C\_WeaponM4A1Silencer](/cs2/dumped_data/schema/client/C_WeaponM4A1Silencer) | - | client | class |
| [C\_WeaponMAC10](/cs2/dumped_data/schema/client/C_WeaponMAC10) | - | client | class |
| [C\_WeaponMag7](/cs2/dumped_data/schema/client/C_WeaponMag7) | - | client | class |
| [C\_WeaponMP5SD](/cs2/dumped_data/schema/client/C_WeaponMP5SD) | - | client | class |
| [C\_WeaponMP7](/cs2/dumped_data/schema/client/C_WeaponMP7) | - | client | class |
| [C\_WeaponMP9](/cs2/dumped_data/schema/client/C_WeaponMP9) | - | client | class |
| [C\_WeaponNegev](/cs2/dumped_data/schema/client/C_WeaponNegev) | - | client | class |
| [C\_WeaponP250](/cs2/dumped_data/schema/client/C_WeaponP250) | - | client | class |
| [C\_WeaponP90](/cs2/dumped_data/schema/client/C_WeaponP90) | - | client | class |
| [C\_WeaponRevolver](/cs2/dumped_data/schema/client/C_WeaponRevolver) | - | client | class |
| [C\_WeaponSCAR20](/cs2/dumped_data/schema/client/C_WeaponSCAR20) | - | client | class |
| [C\_WeaponSG556](/cs2/dumped_data/schema/client/C_WeaponSG556) | - | client | class |
| [C\_WeaponSSG08](/cs2/dumped_data/schema/client/C_WeaponSSG08) | - | client | class |
| [C\_WeaponTaser](/cs2/dumped_data/schema/client/C_WeaponTaser) | - | client | class |
| [C\_WeaponTec9](/cs2/dumped_data/schema/client/C_WeaponTec9) | - | client | class |
| [C\_WeaponUMP45](/cs2/dumped_data/schema/client/C_WeaponUMP45) | - | client | class |
| [C\_WeaponUSPSilencer](/cs2/dumped_data/schema/client/C_WeaponUSPSilencer) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSWeaponBaseGun](/cs2/dumped_data/schema/server/CCSWeaponBaseGun) | class | - |

