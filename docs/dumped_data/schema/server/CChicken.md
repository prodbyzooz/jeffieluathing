> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CChicken"
navbar: dynamic
asidebar: hide
---
# CChicken

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `13040 (0x32F0)`
- Size bytes: `13040`
- Parent: `IHasAttributes`
- Inherited fields: `208`
- Product: Counter-Strike 2

## Inheritance

- [CDynamicProp](/cs2/dumped_data/schema/server/CDynamicProp) (class)
- [CBreakableProp](/cs2/dumped_data/schema/server/CBreakableProp) (class)
- [CBaseProp](/cs2/dumped_data/schema/server/CBaseProp) (class)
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
| `m_AttributeManager` | [CAttributeContainer](/cs2/dumped_data/schema/server/CAttributeContainer) | 3248 (0x0CB0) | - | - | - |
| `m_updateTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4328 (0x10E8) | - | - | - |
| `m_stuckAnchor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4352 (0x1100) | - | - | - |
| `m_collisionStuckTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4368 (0x1110) | - | - | - |
| `m_isOnGround` | [boolean](/cs2/api_reference/lua/base#boolean) | 4392 (0x1128) | - | - | - |
| `m_vFallVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4396 (0x112C) | - | - | - |
| `m_desiredActivity` | [EChickenActivity](/cs2/dumped_data/schema/server/EChickenActivity) | 4408 (0x1138) | - | - | - |
| `m_currentActivity` | [EChickenActivity](/cs2/dumped_data/schema/server/EChickenActivity) | 4412 (0x113C) | - | - | - |
| `m_activityTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4416 (0x1140) | - | - | - |
| `m_turnRate` | [number](/cs2/api_reference/lua/base#number) | 4440 (0x1158) | - | - | - |
| `m_fleeFrom` | [value.View](/cs2/api_reference/engine/value#valueview) | 4444 (0x115C) | - | - | - |
| `m_moveRateThrottleTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4448 (0x1160) | - | - | - |
| `m_startleTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4472 (0x1178) | - | - | - |
| `m_vocalizeTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4496 (0x1190) | - | - | - |
| `m_leader` | [value.View](/cs2/api_reference/engine/value#valueview) | 4520 (0x11A8) | - | - | - |
| `m_owner` | [value.View](/cs2/api_reference/engine/value#valueview) | 4524 (0x11AC) | - | - | - |
| `m_reuseTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4544 (0x11C0) | - | - | - |
| `m_jumpTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 4568 (0x11D8) | - | - | - |
| `m_flLastJumpTime` | [number](/cs2/api_reference/lua/base#number) | 4592 (0x11F0) | - | - | - |
| `m_repathTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 12800 (0x3200) | - | - | - |
| `m_vecPathGoal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12952 (0x3298) | - | - | - |
| `m_flActiveFollowStartTime` | [number](/cs2/api_reference/lua/base#number) | 12964 (0x32A4) | - | - | - |
| `m_followMinuteTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 12968 (0x32A8) | - | - | - |
| `m_BlockDirectionTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 13000 (0x32C8) | - | - | - |
| `m_bSpawnDyingParticles` | [boolean](/cs2/api_reference/lua/base#boolean) | 13026 (0x32E2) | - | - | - |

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

## Inherited Fields From CBaseProp

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bModelOverrodeBlockLOS` | [boolean](/cs2/api_reference/lua/base#boolean) | 2624 (0x0A40) | - | - | - |
| `m_iShapeType` | [number](/cs2/api_reference/lua/base#number) | 2628 (0x0A44) | - | - | - |
| `m_bConformToCollisionBounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 2632 (0x0A48) | - | - | - |
| `m_mPreferredCatchTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 2640 (0x0A50) | - | - | - |

## Inherited Fields From CBreakableProp

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CPropDataComponent` | [CPropDataComponent](/cs2/dumped_data/schema/server/CPropDataComponent) | 2680 (0x0A78) | - | - | - |
| `m_OnStartDeath` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2744 (0x0AB8) | - | - | - |
| `m_OnBreak` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2768 (0x0AD0) | - | - | - |
| `m_OnHealthChanged` | [value.View](/cs2/api_reference/engine/value#valueview) | 2792 (0x0AE8) | - | - | - |
| `m_OnTakeDamage` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 2824 (0x0B08) | - | - | - |
| `m_impactEnergyScale` | [number](/cs2/api_reference/lua/base#number) | 2848 (0x0B20) | - | - | - |
| `m_iMinHealthDmg` | [number](/cs2/api_reference/lua/base#number) | 2852 (0x0B24) | - | - | - |
| `m_preferredCarryAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 2856 (0x0B28) | - | - | - |
| `m_flPressureDelay` | [number](/cs2/api_reference/lua/base#number) | 2868 (0x0B34) | - | - | - |
| `m_flDefBurstScale` | [number](/cs2/api_reference/lua/base#number) | 2872 (0x0B38) | - | - | - |
| `m_vDefBurstOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2876 (0x0B3C) | - | - | - |
| `m_hBreaker` | [value.View](/cs2/api_reference/engine/value#valueview) | 2888 (0x0B48) | - | - | - |
| `m_PerformanceMode` | [PerformanceMode\_t](/cs2/dumped_data/schema/server/PerformanceMode_t) | 2892 (0x0B4C) | - | - | - |
| `m_flPreventDamageBeforeTime` | [number](/cs2/api_reference/lua/base#number) | 2896 (0x0B50) | - | - | - |
| `m_BreakableContentsType` | [BreakableContentsType\_t](/cs2/dumped_data/schema/server/BreakableContentsType_t) | 2900 (0x0B54) | - | - | - |
| `m_strBreakableContentsPropGroupOverride` | [string](/cs2/api_reference/lua/base#string) | 2904 (0x0B58) | - | - | - |
| `m_strBreakableContentsParticleOverride` | [string](/cs2/api_reference/lua/base#string) | 2912 (0x0B60) | - | - | - |
| `m_bHasBreakPiecesOrCommands` | [boolean](/cs2/api_reference/lua/base#boolean) | 2920 (0x0B68) | - | - | - |
| `m_explodeDamage` | [number](/cs2/api_reference/lua/base#number) | 2924 (0x0B6C) | - | - | - |
| `m_explodeRadius` | [number](/cs2/api_reference/lua/base#number) | 2928 (0x0B70) | - | - | - |
| `m_sExplosionType` | [string](/cs2/api_reference/lua/base#string) | 2936 (0x0B78) | - | - | - |
| `m_explosionDelay` | [number](/cs2/api_reference/lua/base#number) | 2944 (0x0B80) | - | - | - |
| `m_explosionBuildupSound` | [string](/cs2/api_reference/lua/base#string) | 2952 (0x0B88) | - | - | - |
| `m_explosionCustomEffect` | [string](/cs2/api_reference/lua/base#string) | 2960 (0x0B90) | - | - | - |
| `m_explosionCustomSound` | [string](/cs2/api_reference/lua/base#string) | 2968 (0x0B98) | - | - | - |
| `m_explosionModifier` | [string](/cs2/api_reference/lua/base#string) | 2976 (0x0BA0) | - | - | - |
| `m_hPhysicsAttacker` | [value.View](/cs2/api_reference/engine/value#valueview) | 2984 (0x0BA8) | - | - | - |
| `m_flLastPhysicsInfluenceTime` | [number](/cs2/api_reference/lua/base#number) | 2988 (0x0BAC) | - | - | - |
| `m_flDefaultFadeScale` | [number](/cs2/api_reference/lua/base#number) | 2992 (0x0BB0) | - | - | - |
| `m_hLastAttacker` | [value.View](/cs2/api_reference/engine/value#valueview) | 2996 (0x0BB4) | - | - | - |
| `m_iszPuntSound` | [string](/cs2/api_reference/lua/base#string) | 3000 (0x0BB8) | - | - | - |
| `m_bUsePuntSound` | [boolean](/cs2/api_reference/lua/base#boolean) | 3008 (0x0BC0) | - | - | - |
| `m_bOriginalBlockLOS` | [boolean](/cs2/api_reference/lua/base#boolean) | 3009 (0x0BC1) | - | - | - |

## Inherited Fields From CDynamicProp

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bGraphControllerEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3024 (0x0BD0) | - | - | - |
| `m_bCreateNavObstacle` | [boolean](/cs2/api_reference/lua/base#boolean) | 3040 (0x0BE0) | - | - | - |
| `m_bNavObstacleUpdatesOverridden` | [boolean](/cs2/api_reference/lua/base#boolean) | 3041 (0x0BE1) | - | - | - |
| `m_bUseHitboxesForRenderBox` | [boolean](/cs2/api_reference/lua/base#boolean) | 3042 (0x0BE2) | - | - | - |
| `m_bUseAnimGraph` | [boolean](/cs2/api_reference/lua/base#boolean) | 3043 (0x0BE3) | - | - | - |
| `m_pOutputAnimBegun` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3048 (0x0BE8) | - | - | - |
| `m_pOutputAnimOver` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3072 (0x0C00) | - | - | - |
| `m_pOutputAnimLoopCycleOver` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3096 (0x0C18) | - | - | - |
| `m_OnAnimReachedStart` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3120 (0x0C30) | - | - | - |
| `m_OnAnimReachedEnd` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 3144 (0x0C48) | - | - | - |
| `m_iszIdleAnim` | [string](/cs2/api_reference/lua/base#string) | 3168 (0x0C60) | - | - | - |
| `m_nIdleAnimLoopMode` | [AnimLoopMode\_t](/cs2/dumped_data/schema/server/AnimLoopMode_t) | 3176 (0x0C68) | - | - | - |
| `m_bRandomizeCycle` | [boolean](/cs2/api_reference/lua/base#boolean) | 3180 (0x0C6C) | - | - | - |
| `m_bStartDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3181 (0x0C6D) | - | - | - |
| `m_bFiredStartEndOutput` | [boolean](/cs2/api_reference/lua/base#boolean) | 3182 (0x0C6E) | - | - | - |
| `m_bForceNpcExclude` | [boolean](/cs2/api_reference/lua/base#boolean) | 3183 (0x0C6F) | - | - | `MNotSaved` |
| `m_bCreateMovableSurfaceGraph` | [boolean](/cs2/api_reference/lua/base#boolean) | 3184 (0x0C70) | - | - | - |
| `m_bCreateNonSolid` | [boolean](/cs2/api_reference/lua/base#boolean) | 3185 (0x0C71) | - | - | `MNotSaved` |
| `m_bIsOverrideProp` | [boolean](/cs2/api_reference/lua/base#boolean) | 3186 (0x0C72) | - | - | `MNotSaved` |
| `m_iInitialGlowState` | [number](/cs2/api_reference/lua/base#number) | 3188 (0x0C74) | - | - | - |
| `m_nGlowRange` | [number](/cs2/api_reference/lua/base#number) | 3192 (0x0C78) | - | - | - |
| `m_nGlowRangeMin` | [number](/cs2/api_reference/lua/base#number) | 3196 (0x0C7C) | - | - | - |
| `m_glowColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 3200 (0x0C80) | - | - | - |
| `m_nGlowTeam` | [number](/cs2/api_reference/lua/base#number) | 3204 (0x0C84) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_Chicken](/cs2/dumped_data/schema/client/C_Chicken) | class | - |

