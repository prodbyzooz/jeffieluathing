> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OmniLight"
navbar: dynamic
asidebar: hide
---
# C\_OmniLight

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `5048 (0x13B8)`
- Size bytes: `5048`
- Parent: `C_BarnLight`
- Inherited fields: `208`
- Product: Counter-Strike 2

## Inheritance

- [C\_BarnLight](/cs2/dumped_data/schema/client/C_BarnLight) (class)
- [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) (class)
- [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flInnerAngle` | [number](/cs2/api_reference/lua/base#number) | 5032 (0x13A8) | - | - | - |
| `m_flOuterAngle` | [number](/cs2/api_reference/lua/base#number) | 5036 (0x13AC) | - | - | - |
| `m_bShowLight` | [boolean](/cs2/api_reference/lua/base#boolean) | 5040 (0x13B0) | - | - | - |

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

## Inherited Fields From C\_BarnLight

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 4248 (0x1098) | - | - | - |
| `m_nColorMode` | [number](/cs2/api_reference/lua/base#number) | 4252 (0x109C) | - | - | - |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 4256 (0x10A0) | - | - | - |
| `m_flColorTemperature` | [number](/cs2/api_reference/lua/base#number) | 4260 (0x10A4) | - | - | - |
| `m_flBrightness` | [number](/cs2/api_reference/lua/base#number) | 4264 (0x10A8) | - | - | - |
| `m_flBrightnessScale` | [number](/cs2/api_reference/lua/base#number) | 4268 (0x10AC) | - | - | - |
| `m_nDirectLight` | [number](/cs2/api_reference/lua/base#number) | 4272 (0x10B0) | - | - | - |
| `m_nBakedShadowIndex` | [number](/cs2/api_reference/lua/base#number) | 4276 (0x10B4) | - | - | - |
| `m_nLightPathUniqueId` | [number](/cs2/api_reference/lua/base#number) | 4280 (0x10B8) | - | - | - |
| `m_nLightMapUniqueId` | [number](/cs2/api_reference/lua/base#number) | 4284 (0x10BC) | - | - | - |
| `m_nLuminaireShape` | [number](/cs2/api_reference/lua/base#number) | 4288 (0x10C0) | - | - | - |
| `m_flLuminaireSize` | [number](/cs2/api_reference/lua/base#number) | 4292 (0x10C4) | - | - | - |
| `m_flLuminaireAnisotropy` | [number](/cs2/api_reference/lua/base#number) | 4296 (0x10C8) | - | - | - |
| `m_LightStyleString` | [string](/cs2/api_reference/lua/base#string) | 4304 (0x10D0) | - | - | - |
| `m_flLightStyleStartTime` | [number](/cs2/api_reference/lua/base#number) | 4312 (0x10D8) | - | - | - |
| `m_QueuedLightStyleStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 4320 (0x10E0) | - | - | - |
| `m_LightStyleEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 4344 (0x10F8) | - | - | - |
| `m_LightStyleTargets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity)&gt; | 4368 (0x1110) | - | - | - |
| `m_StyleEvent` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput), 4&gt; | 4392 (0x1128) | - | - | - |
| `m_hLightCookie` | [value.View](/cs2/api_reference/engine/value#valueview) | 4488 (0x1188) | - | - | - |
| `m_flShape` | [number](/cs2/api_reference/lua/base#number) | 4496 (0x1190) | - | - | - |
| `m_flSoftX` | [number](/cs2/api_reference/lua/base#number) | 4500 (0x1194) | - | - | - |
| `m_flSoftY` | [number](/cs2/api_reference/lua/base#number) | 4504 (0x1198) | - | - | - |
| `m_flSkirt` | [number](/cs2/api_reference/lua/base#number) | 4508 (0x119C) | - | - | - |
| `m_flSkirtNear` | [number](/cs2/api_reference/lua/base#number) | 4512 (0x11A0) | - | - | - |
| `m_vSizeParams` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4516 (0x11A4) | - | - | - |
| `m_flRange` | [number](/cs2/api_reference/lua/base#number) | 4528 (0x11B0) | - | - | - |
| `m_vShear` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4532 (0x11B4) | - | - | - |
| `m_nBakeSpecularToCubemaps` | [number](/cs2/api_reference/lua/base#number) | 4544 (0x11C0) | - | - | - |
| `m_vBakeSpecularToCubemapsSize` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4548 (0x11C4) | - | - | - |
| `m_flBakeSpecularToCubemapsScale` | [number](/cs2/api_reference/lua/base#number) | 4560 (0x11D0) | - | - | - |
| `m_nCastShadows` | [number](/cs2/api_reference/lua/base#number) | 4564 (0x11D4) | - | - | - |
| `m_nShadowMapSize` | [number](/cs2/api_reference/lua/base#number) | 4568 (0x11D8) | - | - | - |
| `m_nShadowPriority` | [number](/cs2/api_reference/lua/base#number) | 4572 (0x11DC) | - | - | - |
| `m_bContactShadow` | [boolean](/cs2/api_reference/lua/base#boolean) | 4576 (0x11E0) | - | - | - |
| `m_bForceShadowsEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 4577 (0x11E1) | - | - | - |
| `m_nBounceLight` | [number](/cs2/api_reference/lua/base#number) | 4580 (0x11E4) | - | - | - |
| `m_flBounceScale` | [number](/cs2/api_reference/lua/base#number) | 4584 (0x11E8) | - | - | - |
| `m_flMinRoughness` | [number](/cs2/api_reference/lua/base#number) | 4588 (0x11EC) | - | - | - |
| `m_vAlternateColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4592 (0x11F0) | - | - | - |
| `m_fAlternateColorBrightness` | [number](/cs2/api_reference/lua/base#number) | 4604 (0x11FC) | - | - | - |
| `m_nFog` | [number](/cs2/api_reference/lua/base#number) | 4608 (0x1200) | - | - | - |
| `m_flFogStrength` | [number](/cs2/api_reference/lua/base#number) | 4612 (0x1204) | - | - | - |
| `m_nFogShadows` | [number](/cs2/api_reference/lua/base#number) | 4616 (0x1208) | - | - | - |
| `m_flFogScale` | [number](/cs2/api_reference/lua/base#number) | 4620 (0x120C) | - | - | - |
| `m_flFadeSizeStart` | [number](/cs2/api_reference/lua/base#number) | 4624 (0x1210) | - | - | - |
| `m_flFadeSizeEnd` | [number](/cs2/api_reference/lua/base#number) | 4628 (0x1214) | - | - | - |
| `m_flShadowFadeSizeStart` | [number](/cs2/api_reference/lua/base#number) | 4632 (0x1218) | - | - | - |
| `m_flShadowFadeSizeEnd` | [number](/cs2/api_reference/lua/base#number) | 4636 (0x121C) | - | - | - |
| `m_bPrecomputedFieldsValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 4640 (0x1220) | - | - | - |
| `m_vPrecomputedBoundsMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4644 (0x1224) | - | - | - |
| `m_vPrecomputedBoundsMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4656 (0x1230) | - | - | - |
| `m_vPrecomputedOBBOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4668 (0x123C) | - | - | - |
| `m_vPrecomputedOBBAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4680 (0x1248) | - | - | - |
| `m_vPrecomputedOBBExtent` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4692 (0x1254) | - | - | - |
| `m_nPrecomputedSubFrusta` | [number](/cs2/api_reference/lua/base#number) | 4704 (0x1260) | - | - | - |
| `m_vPrecomputedOBBOrigin0` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4708 (0x1264) | - | - | - |
| `m_vPrecomputedOBBAngles0` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4720 (0x1270) | - | - | - |
| `m_vPrecomputedOBBExtent0` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4732 (0x127C) | - | - | - |
| `m_vPrecomputedOBBOrigin1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4744 (0x1288) | - | - | - |
| `m_vPrecomputedOBBAngles1` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4756 (0x1294) | - | - | - |
| `m_vPrecomputedOBBExtent1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4768 (0x12A0) | - | - | - |
| `m_vPrecomputedOBBOrigin2` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4780 (0x12AC) | - | - | - |
| `m_vPrecomputedOBBAngles2` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4792 (0x12B8) | - | - | - |
| `m_vPrecomputedOBBExtent2` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4804 (0x12C4) | - | - | - |
| `m_vPrecomputedOBBOrigin3` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4816 (0x12D0) | - | - | - |
| `m_vPrecomputedOBBAngles3` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4828 (0x12DC) | - | - | - |
| `m_vPrecomputedOBBExtent3` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4840 (0x12E8) | - | - | - |
| `m_vPrecomputedOBBOrigin4` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4852 (0x12F4) | - | - | - |
| `m_vPrecomputedOBBAngles4` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4864 (0x1300) | - | - | - |
| `m_vPrecomputedOBBExtent4` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4876 (0x130C) | - | - | - |
| `m_vPrecomputedOBBOrigin5` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4888 (0x1318) | - | - | - |
| `m_vPrecomputedOBBAngles5` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 4900 (0x1324) | - | - | - |
| `m_vPrecomputedOBBExtent5` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4912 (0x1330) | - | - | - |
| `m_bInitialBoneSetup` | [boolean](/cs2/api_reference/lua/base#boolean) | 4992 (0x1380) | - | - | `MNotSaved` |
| `m_VisClusters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 5000 (0x1388) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [COmniLight](/cs2/dumped_data/schema/server/COmniLight) | class | - |
| Deadlock | client | [C\_OmniLight](/deadlock/dumped_data/schema/client/C_OmniLight) | class | differs |

