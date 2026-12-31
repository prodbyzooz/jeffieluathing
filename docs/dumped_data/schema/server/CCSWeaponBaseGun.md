> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSWeaponBaseGun"
navbar: dynamic
asidebar: hide
---
# CCSWeaponBaseGun

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `4768 (0x12A0)`
- Size bytes: `4768`
- Parent: `CCSWeaponBase`
- Inherited fields: `222`
- Product: Counter-Strike 2

## Inheritance

- [CCSWeaponBase](/cs2/dumped_data/schema/server/CCSWeaponBase) (class)
- [CBasePlayerWeapon](/cs2/dumped_data/schema/server/CBasePlayerWeapon) (class)
- [CEconEntity](/cs2/dumped_data/schema/server/CEconEntity) (class)
- [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) (class)
- [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)
- [IHasAttributes](/cs2/dumped_data/schema/server/IHasAttributes) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_zoomLevel` | [number](/cs2/api_reference/lua/base#number) | 4736 (0x1280) | - | - | - |
| `m_iBurstShotsRemaining` | [number](/cs2/api_reference/lua/base#number) | 4740 (0x1284) | - | - | - |
| `m_silencedModelIndex` | [number](/cs2/api_reference/lua/base#number) | 4752 (0x1290) | - | - | - |
| `m_inPrecache` | [boolean](/cs2/api_reference/lua/base#boolean) | 4756 (0x1294) | - | - | - |
| `m_bNeedsBoltAction` | [boolean](/cs2/api_reference/lua/base#boolean) | 4757 (0x1295) | - | - | - |
| `m_nRevolverCylinderIdx` | [number](/cs2/api_reference/lua/base#number) | 4760 (0x1298) | - | - | - |
| `m_bSkillReloadAvailable` | [boolean](/cs2/api_reference/lua/base#boolean) | 4764 (0x129C) | - | - | - |
| `m_bSkillReloadLiftedReloadKey` | [boolean](/cs2/api_reference/lua/base#boolean) | 4765 (0x129D) | - | - | - |
| `m_bSkillBoltInterruptAvailable` | [boolean](/cs2/api_reference/lua/base#boolean) | 4766 (0x129E) | - | - | - |
| `m_bSkillBoltLiftedFireKey` | [boolean](/cs2/api_reference/lua/base#boolean) | 4767 (0x129F) | - | - | - |

## Inherited Fields From IHasAttributes

No fields.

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

## Inherited Fields From CEconEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_AttributeManager` | [CAttributeContainer](/cs2/dumped_data/schema/server/CAttributeContainer) | 2648 (0x0A58) | - | - | - |
| `m_OriginalOwnerXuidLow` | [number](/cs2/api_reference/lua/base#number) | 3728 (0x0E90) | - | - | - |
| `m_OriginalOwnerXuidHigh` | [number](/cs2/api_reference/lua/base#number) | 3732 (0x0E94) | - | - | - |
| `m_nFallbackPaintKit` | [number](/cs2/api_reference/lua/base#number) | 3736 (0x0E98) | - | - | - |
| `m_nFallbackSeed` | [number](/cs2/api_reference/lua/base#number) | 3740 (0x0E9C) | - | - | - |
| `m_flFallbackWear` | [number](/cs2/api_reference/lua/base#number) | 3744 (0x0EA0) | - | - | - |
| `m_nFallbackStatTrak` | [number](/cs2/api_reference/lua/base#number) | 3748 (0x0EA4) | - | - | - |
| `m_hOldProvidee` | [value.View](/cs2/api_reference/engine/value#valueview) | 3752 (0x0EA8) | - | - | - |
| `m_iOldOwnerClass` | [number](/cs2/api_reference/lua/base#number) | 3756 (0x0EAC) | - | - | - |

## Inherited Fields From CBasePlayerWeapon

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNextPrimaryAttackTick` | [number](/cs2/api_reference/lua/base#number) | 3760 (0x0EB0) | - | - | - |
| `m_flNextPrimaryAttackTickRatio` | [number](/cs2/api_reference/lua/base#number) | 3764 (0x0EB4) | - | - | - |
| `m_nNextSecondaryAttackTick` | [number](/cs2/api_reference/lua/base#number) | 3768 (0x0EB8) | - | - | - |
| `m_flNextSecondaryAttackTickRatio` | [number](/cs2/api_reference/lua/base#number) | 3772 (0x0EBC) | - | - | - |
| `m_iClip1` | [number](/cs2/api_reference/lua/base#number) | 3776 (0x0EC0) | - | - | - |
| `m_iClip2` | [number](/cs2/api_reference/lua/base#number) | 3780 (0x0EC4) | - | - | - |
| `m_pReserveAmmo` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 3784 (0x0EC8) | - | - | - |
| `m_OnPlayerUse` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3792 (0x0ED0) | - | - | - |

## Inherited Fields From CCSWeaponBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRemoveable` | [boolean](/cs2/api_reference/lua/base#boolean) | 3832 (0x0EF8) | - | - | - |
| `m_bPlayerAmmoStockOnPickup` | [boolean](/cs2/api_reference/lua/base#boolean) | 3833 (0x0EF9) | - | - | - |
| `m_bRequireUseToTouch` | [boolean](/cs2/api_reference/lua/base#boolean) | 3834 (0x0EFA) | - | - | - |
| `m_iWeaponGameplayAnimState` | [WeaponGameplayAnimState](/cs2/dumped_data/schema/server/WeaponGameplayAnimState) | 3836 (0x0EFC) | - | - | - |
| `m_flWeaponGameplayAnimStateTimestamp` | [number](/cs2/api_reference/lua/base#number) | 3840 (0x0F00) | - | - | - |
| `m_flInspectCancelCompleteTime` | [number](/cs2/api_reference/lua/base#number) | 3844 (0x0F04) | - | - | - |
| `m_bInspectPending` | [boolean](/cs2/api_reference/lua/base#boolean) | 3848 (0x0F08) | - | - | - |
| `m_bInspectShouldLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 3849 (0x0F09) | - | - | - |
| `m_nLastEmptySoundCmdNum` | [number](/cs2/api_reference/lua/base#number) | 3892 (0x0F34) | - | - | - |
| `m_bFireOnEmpty` | [boolean](/cs2/api_reference/lua/base#boolean) | 3920 (0x0F50) | - | - | - |
| `m_OnPlayerPickup` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3928 (0x0F58) | - | - | - |
| `m_weaponMode` | [CSWeaponMode](/cs2/dumped_data/schema/server/CSWeaponMode) | 3952 (0x0F70) | - | - | - |
| `m_flTurningInaccuracyDelta` | [number](/cs2/api_reference/lua/base#number) | 3956 (0x0F74) | - | - | - |
| `m_vecTurningInaccuracyEyeDirLast` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3960 (0x0F78) | - | - | - |
| `m_flTurningInaccuracy` | [number](/cs2/api_reference/lua/base#number) | 3972 (0x0F84) | - | - | - |
| `m_fAccuracyPenalty` | [number](/cs2/api_reference/lua/base#number) | 3976 (0x0F88) | - | - | - |
| `m_flLastAccuracyUpdateTime` | [number](/cs2/api_reference/lua/base#number) | 3980 (0x0F8C) | - | - | - |
| `m_fAccuracySmoothedForZoom` | [number](/cs2/api_reference/lua/base#number) | 3984 (0x0F90) | - | - | - |
| `m_iRecoilIndex` | [number](/cs2/api_reference/lua/base#number) | 3988 (0x0F94) | - | - | - |
| `m_flRecoilIndex` | [number](/cs2/api_reference/lua/base#number) | 3992 (0x0F98) | - | - | - |
| `m_bBurstMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 3996 (0x0F9C) | - | - | - |
| `m_nPostponeFireReadyTicks` | [number](/cs2/api_reference/lua/base#number) | 4000 (0x0FA0) | - | - | - |
| `m_flPostponeFireReadyFrac` | [number](/cs2/api_reference/lua/base#number) | 4004 (0x0FA4) | - | - | - |
| `m_bInReload` | [boolean](/cs2/api_reference/lua/base#boolean) | 4008 (0x0FA8) | - | - | - |
| `m_nDeployTick` | [number](/cs2/api_reference/lua/base#number) | 4012 (0x0FAC) | - | - | - |
| `m_flAttackHoldStartTime` | [number](/cs2/api_reference/lua/base#number) | 4016 (0x0FB0) | - | - | - |
| `m_flDroppedAtTime` | [number](/cs2/api_reference/lua/base#number) | 4020 (0x0FB4) | - | - | - |
| `m_bIsHauledBack` | [boolean](/cs2/api_reference/lua/base#boolean) | 4028 (0x0FBC) | - | - | - |
| `m_bSilencerOn` | [boolean](/cs2/api_reference/lua/base#boolean) | 4029 (0x0FBD) | - | - | - |
| `m_flTimeSilencerSwitchComplete` | [number](/cs2/api_reference/lua/base#number) | 4032 (0x0FC0) | - | - | - |
| `m_bIsInStealthReload` | [boolean](/cs2/api_reference/lua/base#boolean) | 4036 (0x0FC4) | - | - | - |
| `m_bInSilentReloadSection` | [boolean](/cs2/api_reference/lua/base#boolean) | 4037 (0x0FC5) | - | - | - |
| `m_bSilentReloadStatPending` | [boolean](/cs2/api_reference/lua/base#boolean) | 4038 (0x0FC6) | - | - | - |
| `m_flStealthReloadHoldStartTime` | [number](/cs2/api_reference/lua/base#number) | 4040 (0x0FC8) | - | - | - |
| `m_bReloadHeldSinceStart` | [boolean](/cs2/api_reference/lua/base#boolean) | 4044 (0x0FCC) | - | - | - |
| `m_flWeaponActionPlaybackRate` | [number](/cs2/api_reference/lua/base#number) | 4048 (0x0FD0) | - | - | - |
| `m_iOriginalTeamNumber` | [number](/cs2/api_reference/lua/base#number) | 4052 (0x0FD4) | - | - | - |
| `m_iMostRecentTeamNumber` | [number](/cs2/api_reference/lua/base#number) | 4056 (0x0FD8) | - | - | - |
| `m_bDroppedNearBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 4060 (0x0FDC) | - | - | - |
| `m_flNextAttackRenderTimeOffset` | [number](/cs2/api_reference/lua/base#number) | 4064 (0x0FE0) | - | - | - |
| `m_bCanBePickedUp` | [boolean](/cs2/api_reference/lua/base#boolean) | 4088 (0x0FF8) | - | - | - |
| `m_bUseCanOverrideNextOwnerTouchTime` | [boolean](/cs2/api_reference/lua/base#boolean) | 4089 (0x0FF9) | - | - | - |
| `m_nextOwnerTouchTime` | [number](/cs2/api_reference/lua/base#number) | 4092 (0x0FFC) | - | - | - |
| `m_nextPrevOwnerTouchTime` | [number](/cs2/api_reference/lua/base#number) | 4096 (0x1000) | - | - | - |
| `m_nextPrevOwnerUseTime` | [number](/cs2/api_reference/lua/base#number) | 4104 (0x1008) | - | - | - |
| `m_hPrevOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 4108 (0x100C) | - | - | - |
| `m_nDropTick` | [number](/cs2/api_reference/lua/base#number) | 4112 (0x1010) | - | - | - |
| `m_bWasActiveWeaponWhenDropped` | [boolean](/cs2/api_reference/lua/base#boolean) | 4116 (0x1014) | - | - | - |
| `m_donated` | [boolean](/cs2/api_reference/lua/base#boolean) | 4148 (0x1034) | - | - | - |
| `m_fLastShotTime` | [number](/cs2/api_reference/lua/base#number) | 4152 (0x1038) | - | - | - |
| `m_bWasOwnedByCT` | [boolean](/cs2/api_reference/lua/base#boolean) | 4156 (0x103C) | - | - | - |
| `m_bWasOwnedByTerrorist` | [boolean](/cs2/api_reference/lua/base#boolean) | 4157 (0x103D) | - | - | - |
| `m_numRemoveUnownedWeaponThink` | [number](/cs2/api_reference/lua/base#number) | 4160 (0x1040) | - | - | - |
| `m_IronSightController` | [CIronSightController](/cs2/dumped_data/schema/server/CIronSightController) | 4256 (0x10A0) | - | - | - |
| `m_iIronSightMode` | [number](/cs2/api_reference/lua/base#number) | 4280 (0x10B8) | - | - | - |
| `m_flLastLOSTraceFailureTime` | [number](/cs2/api_reference/lua/base#number) | 4284 (0x10BC) | - | - | - |
| `m_flWatTickOffset` | [number](/cs2/api_reference/lua/base#number) | 4288 (0x10C0) | - | - | - |
| `m_flLastShakeTime` | [number](/cs2/api_reference/lua/base#number) | 4304 (0x10D0) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAK47](/cs2/dumped_data/schema/server/CAK47) | - | server | class |
| [CDEagle](/cs2/dumped_data/schema/server/CDEagle) | - | server | class |
| [CWeaponAug](/cs2/dumped_data/schema/server/CWeaponAug) | - | server | class |
| [CWeaponAWP](/cs2/dumped_data/schema/server/CWeaponAWP) | - | server | class |
| [CWeaponBizon](/cs2/dumped_data/schema/server/CWeaponBizon) | - | server | class |
| [CWeaponCZ75a](/cs2/dumped_data/schema/server/CWeaponCZ75a) | - | server | class |
| [CWeaponElite](/cs2/dumped_data/schema/server/CWeaponElite) | - | server | class |
| [CWeaponFamas](/cs2/dumped_data/schema/server/CWeaponFamas) | - | server | class |
| [CWeaponFiveSeven](/cs2/dumped_data/schema/server/CWeaponFiveSeven) | - | server | class |
| [CWeaponG3SG1](/cs2/dumped_data/schema/server/CWeaponG3SG1) | - | server | class |
| [CWeaponGalilAR](/cs2/dumped_data/schema/server/CWeaponGalilAR) | - | server | class |
| [CWeaponGlock](/cs2/dumped_data/schema/server/CWeaponGlock) | - | server | class |
| [CWeaponHKP2000](/cs2/dumped_data/schema/server/CWeaponHKP2000) | - | server | class |
| [CWeaponM249](/cs2/dumped_data/schema/server/CWeaponM249) | - | server | class |
| [CWeaponM4A1](/cs2/dumped_data/schema/server/CWeaponM4A1) | - | server | class |
| [CWeaponM4A1Silencer](/cs2/dumped_data/schema/server/CWeaponM4A1Silencer) | - | server | class |
| [CWeaponMAC10](/cs2/dumped_data/schema/server/CWeaponMAC10) | - | server | class |
| [CWeaponMag7](/cs2/dumped_data/schema/server/CWeaponMag7) | - | server | class |
| [CWeaponMP5SD](/cs2/dumped_data/schema/server/CWeaponMP5SD) | - | server | class |
| [CWeaponMP7](/cs2/dumped_data/schema/server/CWeaponMP7) | - | server | class |
| [CWeaponMP9](/cs2/dumped_data/schema/server/CWeaponMP9) | - | server | class |
| [CWeaponNegev](/cs2/dumped_data/schema/server/CWeaponNegev) | - | server | class |
| [CWeaponP250](/cs2/dumped_data/schema/server/CWeaponP250) | - | server | class |
| [CWeaponP90](/cs2/dumped_data/schema/server/CWeaponP90) | - | server | class |
| [CWeaponRevolver](/cs2/dumped_data/schema/server/CWeaponRevolver) | - | server | class |
| [CWeaponSCAR20](/cs2/dumped_data/schema/server/CWeaponSCAR20) | - | server | class |
| [CWeaponSG556](/cs2/dumped_data/schema/server/CWeaponSG556) | - | server | class |
| [CWeaponSSG08](/cs2/dumped_data/schema/server/CWeaponSSG08) | - | server | class |
| [CWeaponTaser](/cs2/dumped_data/schema/server/CWeaponTaser) | - | server | class |
| [CWeaponTec9](/cs2/dumped_data/schema/server/CWeaponTec9) | - | server | class |
| [CWeaponUMP45](/cs2/dumped_data/schema/server/CWeaponUMP45) | - | server | class |
| [CWeaponUSPSilencer](/cs2/dumped_data/schema/server/CWeaponUSPSilencer) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_CSWeaponBaseGun](/cs2/dumped_data/schema/client/C_CSWeaponBaseGun) | class | - |

