> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_BaseEntity"
navbar: dynamic
asidebar: hide
---
# C\_BaseEntity

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1536 (0x0600)`
- Size bytes: `1536`
- Parent: `CEntityInstance`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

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

## Inherited Fields From CEntityInstance

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iszPrivateVScripts` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_pEntity` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 16 (0x10) | - | - | - |
| `m_CScriptComponent` | [CScriptComponent](/cs2/dumped_data/schema/entity2/CScriptComponent)? | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | - | client | class |
| [C\_BaseTrigger](/cs2/dumped_data/schema/client/C_BaseTrigger) | `m_hTouchingEntities` | client | - |
| [C\_Beam](/cs2/dumped_data/schema/client/C_Beam) | `m_hAttachEntity` | client | - |
| [C\_BulletHitModel](/cs2/dumped_data/schema/client/C_BulletHitModel) | `m_hPlayerParent` | client | - |
| [C\_ColorCorrection](/cs2/dumped_data/schema/client/C_ColorCorrection) | - | client | class |
| [C\_CSGO\_EndOfMatchLineupEndpoint](/cs2/dumped_data/schema/client/C_CSGO_EndOfMatchLineupEndpoint) | - | client | class |
| [C\_CSGO\_MapPreviewCameraPath](/cs2/dumped_data/schema/client/C_CSGO_MapPreviewCameraPath) | - | client | class |
| [C\_CSGO\_MapPreviewCameraPathNode](/cs2/dumped_data/schema/client/C_CSGO_MapPreviewCameraPathNode) | - | client | class |
| [C\_CSGO\_TeamPreviewCharacterPosition](/cs2/dumped_data/schema/client/C_CSGO_TeamPreviewCharacterPosition) | - | client | class |
| [C\_CsmFovOverride](/cs2/dumped_data/schema/client/C_CsmFovOverride) | - | client | class |
| [C\_CSMinimapBoundary](/cs2/dumped_data/schema/client/C_CSMinimapBoundary) | - | client | class |
| [C\_CSPetPlacement](/cs2/dumped_data/schema/client/C_CSPetPlacement) | - | client | class |
| [C\_CSPlayerResource](/cs2/dumped_data/schema/client/C_CSPlayerResource) | - | client | class |
| [C\_EntityFlame](/cs2/dumped_data/schema/client/C_EntityFlame) | - | client | class |
| [C\_EnvCombinedLightProbeVolume](/cs2/dumped_data/schema/client/C_EnvCombinedLightProbeVolume) | - | client | class |
| [C\_EnvCubemap](/cs2/dumped_data/schema/client/C_EnvCubemap) | - | client | class |
| [C\_EnvCubemapFog](/cs2/dumped_data/schema/client/C_EnvCubemapFog) | - | client | class |
| [C\_EnvDetailController](/cs2/dumped_data/schema/client/C_EnvDetailController) | - | client | class |
| [C\_EnvLightProbeVolume](/cs2/dumped_data/schema/client/C_EnvLightProbeVolume) | - | client | class |
| [C\_EnvShakeVolume](/cs2/dumped_data/schema/client/C_EnvShakeVolume) | - | client | class |
| [C\_EnvVolumetricFogController](/cs2/dumped_data/schema/client/C_EnvVolumetricFogController) | - | client | class |
| [C\_EnvVolumetricFogVolume](/cs2/dumped_data/schema/client/C_EnvVolumetricFogVolume) | - | client | class |
| [C\_EnvWind](/cs2/dumped_data/schema/client/C_EnvWind) | - | client | class |
| [C\_EnvWindClientside](/cs2/dumped_data/schema/client/C_EnvWindClientside) | - | client | class |
| [C\_EnvWindShared](/cs2/dumped_data/schema/client/C_EnvWindShared) | `m_hEntOwner` | client | - |
| [C\_FogController](/cs2/dumped_data/schema/client/C_FogController) | - | client | class |
| [C\_FuncConveyor](/cs2/dumped_data/schema/client/C_FuncConveyor) | `m_hConveyorModels` | client | - |
| [C\_GameRulesProxy](/cs2/dumped_data/schema/client/C_GameRulesProxy) | - | client | class |
| [C\_GlobalLight](/cs2/dumped_data/schema/client/C_GlobalLight) | - | client | class |
| [C\_GradientFog](/cs2/dumped_data/schema/client/C_GradientFog) | - | client | class |
| [C\_HandleTest](/cs2/dumped_data/schema/client/C_HandleTest) | - | client | class |
| [C\_Hostage](/cs2/dumped_data/schema/client/C_Hostage) | `m_leader` | client | - |
| [C\_InfoLadderDismount](/cs2/dumped_data/schema/client/C_InfoLadderDismount) | - | client | class |
| [C\_InfoVisibilityBox](/cs2/dumped_data/schema/client/C_InfoVisibilityBox) | - | client | class |
| [C\_MapVetoPickController](/cs2/dumped_data/schema/client/C_MapVetoPickController) | - | client | class |
| [C\_ParticleSystem](/cs2/dumped_data/schema/client/C_ParticleSystem) | `m_hControlPointEnts` | client | - |
| [C\_PathParticleRope](/cs2/dumped_data/schema/client/C_PathParticleRope) | - | client | class |
| [C\_PhysMagnet](/cs2/dumped_data/schema/client/C_PhysMagnet) | `m_aAttachedObjects` | client | - |
| [C\_PlayerPing](/cs2/dumped_data/schema/client/C_PlayerPing) | - | client | class |
| [C\_PlayerVisibility](/cs2/dumped_data/schema/client/C_PlayerVisibility) | - | client | class |
| [C\_PointCamera](/cs2/dumped_data/schema/client/C_PointCamera) | - | client | class |
| [C\_PointCommentaryNode](/cs2/dumped_data/schema/client/C_PointCommentaryNode) | `m_hViewPosition` | client | - |
| [C\_PointDeathcamBounds](/cs2/dumped_data/schema/client/C_PointDeathcamBounds) | - | client | class |
| [C\_PointEntity](/cs2/dumped_data/schema/client/C_PointEntity) | - | client | class |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | - | client | class |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_hRemapLineStart` | client | - |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_hRemapLineEnd` | client | - |
| [C\_PointValueRemapper](/cs2/dumped_data/schema/client/C_PointValueRemapper) | `m_hOutputEntities` | client | - |
| [C\_PortraitWorldCallbackHandler](/cs2/dumped_data/schema/client/C_PortraitWorldCallbackHandler) | - | client | class |
| [C\_RopeKeyframe](/cs2/dumped_data/schema/client/C_RopeKeyframe) | `m_hStartPoint` | client | - |
| [C\_RopeKeyframe](/cs2/dumped_data/schema/client/C_RopeKeyframe) | `m_hEndPoint` | client | - |
| [C\_SkyCamera](/cs2/dumped_data/schema/client/C_SkyCamera) | - | client | class |
| [C\_SkyCameraVolume](/cs2/dumped_data/schema/client/C_SkyCameraVolume) | - | client | class |
| [C\_SkyCameraVolumeTarget](/cs2/dumped_data/schema/client/C_SkyCameraVolumeTarget) | - | client | class |
| [C\_SoundAreaEntityBase](/cs2/dumped_data/schema/client/C_SoundAreaEntityBase) | - | client | class |
| [C\_SoundEventBoxHelper](/cs2/dumped_data/schema/client/C_SoundEventBoxHelper) | - | client | class |
| [C\_SoundEventEntity](/cs2/dumped_data/schema/client/C_SoundEventEntity) | - | client | class |
| [C\_SoundOpvarSetPointBase](/cs2/dumped_data/schema/client/C_SoundOpvarSetPointBase) | - | client | class |
| [C\_Sprite](/cs2/dumped_data/schema/client/C_Sprite) | `m_hAttachedToEntity` | client | - |
| [C\_Team](/cs2/dumped_data/schema/client/C_Team) | - | client | class |
| [C\_TintController](/cs2/dumped_data/schema/client/C_TintController) | - | client | class |
| [C\_TonemapController2](/cs2/dumped_data/schema/client/C_TonemapController2) | - | client | class |
| [C\_VoteController](/cs2/dumped_data/schema/client/C_VoteController) | - | client | class |
| [CAttributeManager](/cs2/dumped_data/schema/client/CAttributeManager) | `m_Providers` | client | - |
| [CAttributeManager](/cs2/dumped_data/schema/client/CAttributeManager) | `m_hOuter` | client | - |
| [CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController) | - | client | class |
| [CCitadelSoundOpvarSetOBB](/cs2/dumped_data/schema/client/CCitadelSoundOpvarSetOBB) | - | client | class |
| [CCS\_PortraitWorldCallbackHandler](/cs2/dumped_data/schema/client/CCS_PortraitWorldCallbackHandler) | - | client | class |
| [CCSCustomHudLayout](/cs2/dumped_data/schema/client/CCSCustomHudLayout) | - | client | class |
| [CCSCustomPlayerCamera](/cs2/dumped_data/schema/client/CCSCustomPlayerCamera) | - | client | class |
| [CCSObservableElement](/cs2/dumped_data/schema/client/CCSObservableElement) | - | client | class |
| [CCSPlayer\_HostageServices](/cs2/dumped_data/schema/client/CCSPlayer_HostageServices) | `m_hCarriedHostage` | client | - |
| [CCSPlayer\_HostageServices](/cs2/dumped_data/schema/client/CCSPlayer_HostageServices) | `m_hCarriedHostageProp` | client | - |
| [CCSPlayerBase\_CameraServices](/cs2/dumped_data/schema/client/CCSPlayerBase_CameraServices) | `m_hZoomOwner` | client | - |
| [CCSRadarElement](/cs2/dumped_data/schema/client/CCSRadarElement) | - | client | class |
| [CEnvSoundscape](/cs2/dumped_data/schema/client/CEnvSoundscape) | - | client | class |
| [CFilterMultiple](/cs2/dumped_data/schema/client/CFilterMultiple) | `m_hFilter` | client | - |
| [CGlobalLightBase](/cs2/dumped_data/schema/client/CGlobalLightBase) | `m_hEnvWind` | client | - |
| [CGlobalLightBase](/cs2/dumped_data/schema/client/CGlobalLightBase) | `m_hEnvSky` | client | - |
| [CInfoWorldLayer](/cs2/dumped_data/schema/client/CInfoWorldLayer) | - | client | class |
| [CLightComponent](/cs2/dumped_data/schema/client/CLightComponent) | `m_hAmbientOcclusionProxyPosition0` | client | - |
| [CLightComponent](/cs2/dumped_data/schema/client/CLightComponent) | `m_hAmbientOcclusionProxyPosition1` | client | - |
| [CLightComponent](/cs2/dumped_data/schema/client/CLightComponent) | `m_hAmbientOcclusionProxyPosition2` | client | - |
| [CLightComponent](/cs2/dumped_data/schema/client/CLightComponent) | `m_hAmbientOcclusionProxyPosition3` | client | - |
| [CLogicalEntity](/cs2/dumped_data/schema/client/CLogicalEntity) | - | client | class |
| [CPathSimple](/cs2/dumped_data/schema/client/CPathSimple) | - | client | class |
| [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices) | `m_hViewEntity` | client | - |
| [CPointOrient](/cs2/dumped_data/schema/client/CPointOrient) | - | client | class |
| [CPulseGameBlackboard](/cs2/dumped_data/schema/client/CPulseGameBlackboard) | - | client | class |
| [CRagdollManager](/cs2/dumped_data/schema/client/CRagdollManager) | - | client | class |
| [CSkyboxReference](/cs2/dumped_data/schema/client/CSkyboxReference) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | class | - |
| Deadlock | client | [C\_BaseEntity](/deadlock/dumped_data/schema/client/C_BaseEntity) | class | differs |

