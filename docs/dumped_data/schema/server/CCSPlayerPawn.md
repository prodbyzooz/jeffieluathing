> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerPawn"
navbar: dynamic
asidebar: hide
---
# CCSPlayerPawn

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `5584 (0x15D0)`
- Size bytes: `5584`
- Parent: `CCSPlayerPawnBase`
- Inherited fields: `197`
- Product: Counter-Strike 2

## Inheritance

- [CCSPlayerPawnBase](/cs2/dumped_data/schema/server/CCSPlayerPawnBase) (class)
- [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) (class)
- [CBaseCombatCharacter](/cs2/dumped_data/schema/server/CBaseCombatCharacter) (class)
- [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) (class)
- [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pBulletServices` | [CCSPlayer\_BulletServices](/cs2/dumped_data/schema/server/CCSPlayer_BulletServices)? | 3632 (0x0E30) | - | - | - |
| `m_pHostageServices` | [CCSPlayer\_HostageServices](/cs2/dumped_data/schema/server/CCSPlayer_HostageServices)? | 3640 (0x0E38) | - | - | - |
| `m_pBuyServices` | [CCSPlayer\_BuyServices](/cs2/dumped_data/schema/server/CCSPlayer_BuyServices)? | 3648 (0x0E40) | - | - | - |
| `m_pActionTrackingServices` | [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayer_ActionTrackingServices)? | 3656 (0x0E48) | - | - | - |
| `m_pAimPunchServices` | [CCSPlayer\_AimPunchServices](/cs2/dumped_data/schema/server/CCSPlayer_AimPunchServices)? | 3664 (0x0E50) | - | - | - |
| `m_pRadioServices` | [CCSPlayer\_RadioServices](/cs2/dumped_data/schema/server/CCSPlayer_RadioServices)? | 3672 (0x0E58) | - | - | - |
| `m_pDamageReactServices` | [CCSPlayer\_DamageReactServices](/cs2/dumped_data/schema/server/CCSPlayer_DamageReactServices)? | 3680 (0x0E60) | - | - | - |
| `m_nCharacterDefIndex` | [number](/cs2/api_reference/lua/base#number) | 3688 (0x0E68) | - | - | - |
| `m_bHasFemaleVoice` | [boolean](/cs2/api_reference/lua/base#boolean) | 3690 (0x0E6A) | - | - | - |
| `m_strVOPrefix` | [string](/cs2/api_reference/lua/base#string) | 3696 (0x0E70) | - | - | - |
| `m_szLastPlaceName` | [string](/cs2/api_reference/lua/base#string) | 3704 (0x0E78) | - | - | - |
| `m_bInHostageResetZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3952 (0x0F70) | - | - | - |
| `m_bInBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3953 (0x0F71) | - | - | - |
| `m_TouchingBuyZones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 3960 (0x0F78) | - | - | - |
| `m_bWasInBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3984 (0x0F90) | - | - | - |
| `m_bInHostageRescueZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3985 (0x0F91) | - | - | - |
| `m_bInBombZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3986 (0x0F92) | - | - | - |
| `m_bWasInHostageRescueZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3987 (0x0F93) | - | - | - |
| `m_iRetakesOffering` | [number](/cs2/api_reference/lua/base#number) | 3988 (0x0F94) | - | - | - |
| `m_iRetakesOfferingCard` | [number](/cs2/api_reference/lua/base#number) | 3992 (0x0F98) | - | - | - |
| `m_bRetakesHasDefuseKit` | [boolean](/cs2/api_reference/lua/base#boolean) | 3996 (0x0F9C) | - | - | - |
| `m_bRetakesMVPLastRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 3997 (0x0F9D) | - | - | - |
| `m_iRetakesMVPBoostItem` | [number](/cs2/api_reference/lua/base#number) | 4000 (0x0FA0) | - | - | - |
| `m_RetakesMVPBoostExtraUtility` | [loadout\_slot\_t](/cs2/dumped_data/schema/server/loadout_slot_t) | 4004 (0x0FA4) | - | - | - |
| `m_flHealthShotBoostExpirationTime` | [number](/cs2/api_reference/lua/base#number) | 4008 (0x0FA8) | - | - | - |
| `m_flLandingTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 4012 (0x0FAC) | - | - | - |
| `m_bIsBuyMenuOpen` | [boolean](/cs2/api_reference/lua/base#boolean) | 4016 (0x0FB0) | - | - | - |
| `m_lastLandTime` | [number](/cs2/api_reference/lua/base#number) | 4072 (0x0FE8) | - | - | - |
| `m_bOnGroundLastTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 4076 (0x0FEC) | - | - | - |
| `m_iPlayerLocked` | [number](/cs2/api_reference/lua/base#number) | 4080 (0x0FF0) | - | - | - |
| `m_flTimeOfLastInjury` | [number](/cs2/api_reference/lua/base#number) | 4088 (0x0FF8) | - | - | - |
| `m_flNextSprayDecalTime` | [number](/cs2/api_reference/lua/base#number) | 4092 (0x0FFC) | - | - | - |
| `m_bNextSprayDecalTimeExpedited` | [boolean](/cs2/api_reference/lua/base#boolean) | 4096 (0x1000) | - | - | - |
| `m_nRagdollDamageBone` | [number](/cs2/api_reference/lua/base#number) | 4100 (0x1004) | - | - | - |
| `m_vRagdollDamageForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4104 (0x1008) | - | - | - |
| `m_szRagdollDamageWeaponName` | [string](/cs2/api_reference/lua/base#string) | 4116 (0x1014) | - | - | - |
| `m_bRagdollDamageHeadshot` | [boolean](/cs2/api_reference/lua/base#boolean) | 4180 (0x1054) | - | - | - |
| `m_vRagdollServerOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4184 (0x1058) | - | - | - |
| `m_EconGloves` | [CEconItemView](/cs2/dumped_data/schema/server/CEconItemView) | 4200 (0x1068) | - | - | - |
| `m_nEconGlovesChanged` | [number](/cs2/api_reference/lua/base#number) | 5200 (0x1450) | - | - | - |
| `m_qDeathEyeAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 5204 (0x1454) | - | - | - |
| `m_bLeftHanded` | [boolean](/cs2/api_reference/lua/base#boolean) | 5216 (0x1460) | - | - | - |
| `m_fSwitchedHandednessTime` | [number](/cs2/api_reference/lua/base#number) | 5220 (0x1464) | - | - | - |
| `m_flViewmodelOffsetX` | [number](/cs2/api_reference/lua/base#number) | 5224 (0x1468) | - | - | - |
| `m_flViewmodelOffsetY` | [number](/cs2/api_reference/lua/base#number) | 5228 (0x146C) | - | - | - |
| `m_flViewmodelOffsetZ` | [number](/cs2/api_reference/lua/base#number) | 5232 (0x1470) | - | - | - |
| `m_flViewmodelFOV` | [number](/cs2/api_reference/lua/base#number) | 5236 (0x1474) | - | - | - |
| `m_bIsWalking` | [boolean](/cs2/api_reference/lua/base#boolean) | 5240 (0x1478) | - | - | - |
| `m_fLastGivenDefuserTime` | [number](/cs2/api_reference/lua/base#number) | 5244 (0x147C) | - | - | - |
| `m_fLastGivenBombTime` | [number](/cs2/api_reference/lua/base#number) | 5248 (0x1480) | - | - | - |
| `m_flDealtDamageToEnemyMostRecentTimestamp` | [number](/cs2/api_reference/lua/base#number) | 5252 (0x1484) | - | - | - |
| `m_iDisplayHistoryBits` | [number](/cs2/api_reference/lua/base#number) | 5256 (0x1488) | - | - | - |
| `m_flLastAttackedTeammate` | [number](/cs2/api_reference/lua/base#number) | 5260 (0x148C) | - | - | - |
| `m_allowAutoFollowTime` | [number](/cs2/api_reference/lua/base#number) | 5264 (0x1490) | - | - | - |
| `m_bResetArmorNextSpawn` | [boolean](/cs2/api_reference/lua/base#boolean) | 5268 (0x1494) | - | - | - |
| `m_nLastKillerIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 5272 (0x1498) | - | - | - |
| `m_entitySpottedState` | [EntitySpottedState\_t](/cs2/dumped_data/schema/server/EntitySpottedState_t) | 5280 (0x14A0) | - | - | - |
| `m_nSpotRules` | [number](/cs2/api_reference/lua/base#number) | 5304 (0x14B8) | - | - | - |
| `m_bIsScoped` | [boolean](/cs2/api_reference/lua/base#boolean) | 5308 (0x14BC) | - | - | - |
| `m_bResumeZoom` | [boolean](/cs2/api_reference/lua/base#boolean) | 5309 (0x14BD) | - | - | - |
| `m_bIsDefusing` | [boolean](/cs2/api_reference/lua/base#boolean) | 5310 (0x14BE) | - | - | - |
| `m_bIsGrabbingHostage` | [boolean](/cs2/api_reference/lua/base#boolean) | 5311 (0x14BF) | - | - | - |
| `m_iBlockingUseActionInProgress` | [CSPlayerBlockingUseAction\_t](/cs2/dumped_data/schema/server/CSPlayerBlockingUseAction_t) | 5312 (0x14C0) | - | - | - |
| `m_flEmitSoundTime` | [number](/cs2/api_reference/lua/base#number) | 5316 (0x14C4) | - | - | - |
| `m_bInNoDefuseArea` | [boolean](/cs2/api_reference/lua/base#boolean) | 5320 (0x14C8) | - | - | - |
| `m_iBombSiteIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 5324 (0x14CC) | - | - | - |
| `m_nWhichBombZone` | [number](/cs2/api_reference/lua/base#number) | 5328 (0x14D0) | - | - | - |
| `m_bInBombZoneTrigger` | [boolean](/cs2/api_reference/lua/base#boolean) | 5332 (0x14D4) | - | - | - |
| `m_bWasInBombZoneTrigger` | [boolean](/cs2/api_reference/lua/base#boolean) | 5333 (0x14D5) | - | - | - |
| `m_iShotsFired` | [number](/cs2/api_reference/lua/base#number) | 5336 (0x14D8) | - | - | - |
| `m_flFlinchStack` | [number](/cs2/api_reference/lua/base#number) | 5340 (0x14DC) | - | - | - |
| `m_flVelocityModifier` | [number](/cs2/api_reference/lua/base#number) | 5344 (0x14E0) | - | - | - |
| `m_vecTotalBulletForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5348 (0x14E4) | - | - | - |
| `m_bWaitForNoAttack` | [boolean](/cs2/api_reference/lua/base#boolean) | 5360 (0x14F0) | - | - | - |
| `m_ignoreLadderJumpTime` | [number](/cs2/api_reference/lua/base#number) | 5364 (0x14F4) | - | - | - |
| `m_bKilledByHeadshot` | [boolean](/cs2/api_reference/lua/base#boolean) | 5368 (0x14F8) | - | - | - |
| `m_LastHitBox` | [number](/cs2/api_reference/lua/base#number) | 5372 (0x14FC) | - | - | - |
| `m_pBot` | [CCSBot](/cs2/dumped_data/schema/server/CCSBot)? | 5376 (0x1500) | - | - | - |
| `m_bBotAllowActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 5384 (0x1508) | - | - | - |
| `m_nLastPickupPriority` | [number](/cs2/api_reference/lua/base#number) | 5388 (0x150C) | - | - | - |
| `m_flLastPickupPriorityTime` | [number](/cs2/api_reference/lua/base#number) | 5392 (0x1510) | - | - | - |
| `m_ArmorValue` | [number](/cs2/api_reference/lua/base#number) | 5396 (0x1514) | - | - | - |
| `m_unCurrentEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 5400 (0x1518) | - | - | - |
| `m_unRoundStartEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 5402 (0x151A) | - | - | - |
| `m_unFreezetimeEndEquipmentValue` | [number](/cs2/api_reference/lua/base#number) | 5404 (0x151C) | - | - | - |
| `m_iLastWeaponFireUsercmd` | [number](/cs2/api_reference/lua/base#number) | 5408 (0x1520) | - | - | - |
| `m_bIsSpawning` | [boolean](/cs2/api_reference/lua/base#boolean) | 5412 (0x1524) | - | - | - |
| `m_iDeathFlags` | [number](/cs2/api_reference/lua/base#number) | 5424 (0x1530) | - | - | - |
| `m_bHasDeathInfo` | [boolean](/cs2/api_reference/lua/base#boolean) | 5428 (0x1534) | - | - | - |
| `m_flDeathInfoTime` | [number](/cs2/api_reference/lua/base#number) | 5432 (0x1538) | - | - | - |
| `m_vecDeathInfoOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5436 (0x153C) | - | - | - |
| `m_vecPlayerPatchEconIndices` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 5&gt; | 5448 (0x1548) | - | - | - |
| `m_GunGameImmunityColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 5468 (0x155C) | - | - | - |
| `m_grenadeParameterStashTime` | [number](/cs2/api_reference/lua/base#number) | 5472 (0x1560) | - | - | - |
| `m_bGrenadeParametersStashed` | [boolean](/cs2/api_reference/lua/base#boolean) | 5476 (0x1564) | - | - | - |
| `m_angStashedShootAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 5480 (0x1568) | - | - | - |
| `m_vecStashedGrenadeThrowPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5492 (0x1574) | - | - | - |
| `m_vecStashedGrenadeThrowPawnCenter` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5504 (0x1580) | - | - | - |
| `m_vecStashedVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 5516 (0x158C) | - | - | - |
| `m_bCommittingSuicideOnTeamChange` | [boolean](/cs2/api_reference/lua/base#boolean) | 5536 (0x15A0) | - | - | - |
| `m_wasNotKilledNaturally` | [boolean](/cs2/api_reference/lua/base#boolean) | 5537 (0x15A1) | - | - | - |
| `m_fImmuneToGunGameDamageTime` | [number](/cs2/api_reference/lua/base#number) | 5540 (0x15A4) | - | - | - |
| `m_bGunGameImmunity` | [boolean](/cs2/api_reference/lua/base#boolean) | 5544 (0x15A8) | - | - | - |
| `m_flBigHeadScale` | [number](/cs2/api_reference/lua/base#number) | 5548 (0x15AC) | - | - | - |
| `m_fMolotovDamageTime` | [number](/cs2/api_reference/lua/base#number) | 5552 (0x15B0) | - | - | - |
| `m_angEyeAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 5556 (0x15B4) | - | - | - |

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

## Inherited Fields From CBaseCombatCharacter

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bForceServerRagdoll` | [boolean](/cs2/api_reference/lua/base#boolean) | 2624 (0x0A40) | - | - | - |
| `m_hMyWearables` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 2632 (0x0A48) | - | - | `MNotSaved` |
| `m_impactEnergyScale` | [number](/cs2/api_reference/lua/base#number) | 2656 (0x0A60) | - | - | - |
| `m_bApplyStressDamage` | [boolean](/cs2/api_reference/lua/base#boolean) | 2660 (0x0A64) | - | - | - |
| `m_bDeathEventsDispatched` | [boolean](/cs2/api_reference/lua/base#boolean) | 2661 (0x0A65) | - | - | - |
| `m_vecRelationships` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RelationshipOverride\_t](/cs2/dumped_data/schema/server/RelationshipOverride_t)&gt; | 2728 (0x0AA8) | - | - | - |
| `m_strRelationships` | [string](/cs2/api_reference/lua/base#string) | 2752 (0x0AC0) | - | - | - |
| `m_eHull` | [Hull\_t](/cs2/dumped_data/schema/server/Hull_t) | 2760 (0x0AC8) | - | - | - |
| `m_nNavHullIdx` | [number](/cs2/api_reference/lua/base#number) | 2764 (0x0ACC) | - | - | - |
| `m_movementStats` | [CMovementStatsProperty](/cs2/dumped_data/schema/server/CMovementStatsProperty) | 2768 (0x0AD0) | - | - | - |

## Inherited Fields From CBasePlayerPawn

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pWeaponServices` | [CPlayer\_WeaponServices](/cs2/dumped_data/schema/server/CPlayer_WeaponServices)? | 2832 (0x0B10) | - | - | - |
| `m_pItemServices` | [CPlayer\_ItemServices](/cs2/dumped_data/schema/server/CPlayer_ItemServices)? | 2840 (0x0B18) | - | - | - |
| `m_pAutoaimServices` | [CPlayer\_AutoaimServices](/cs2/dumped_data/schema/server/CPlayer_AutoaimServices)? | 2848 (0x0B20) | - | - | - |
| `m_pObserverServices` | [CPlayer\_ObserverServices](/cs2/dumped_data/schema/server/CPlayer_ObserverServices)? | 2856 (0x0B28) | - | - | - |
| `m_pWaterServices` | [CPlayer\_WaterServices](/cs2/dumped_data/schema/server/CPlayer_WaterServices)? | 2864 (0x0B30) | - | - | - |
| `m_pUseServices` | [CPlayer\_UseServices](/cs2/dumped_data/schema/server/CPlayer_UseServices)? | 2872 (0x0B38) | - | - | - |
| `m_pFlashlightServices` | [CPlayer\_FlashlightServices](/cs2/dumped_data/schema/server/CPlayer_FlashlightServices)? | 2880 (0x0B40) | - | - | - |
| `m_pCameraServices` | [CPlayer\_CameraServices](/cs2/dumped_data/schema/server/CPlayer_CameraServices)? | 2888 (0x0B48) | - | - | - |
| `m_pMovementServices` | [CPlayer\_MovementServices](/cs2/dumped_data/schema/server/CPlayer_MovementServices)? | 2896 (0x0B50) | - | - | - |
| `m_ServerViewAngleChanges` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ViewAngleServerChange\_t](/cs2/dumped_data/schema/server/ViewAngleServerChange_t)&gt; | 2912 (0x0B60) | - | - | `MNotSaved` |
| `v_angle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 3016 (0x0BC8) | - | - | - |
| `v_anglePrevious` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 3028 (0x0BD4) | - | - | - |
| `m_iHideHUD` | [number](/cs2/api_reference/lua/base#number) | 3040 (0x0BE0) | - | - | - |
| `m_skybox3d` | [sky3dparams\_t](/cs2/dumped_data/schema/server/sky3dparams_t) | 3048 (0x0BE8) | - | - | - |
| `m_fTimeLastHurt` | [number](/cs2/api_reference/lua/base#number) | 3192 (0x0C78) | - | - | - |
| `m_flDeathTime` | [number](/cs2/api_reference/lua/base#number) | 3196 (0x0C7C) | - | - | - |
| `m_fNextSuicideTime` | [number](/cs2/api_reference/lua/base#number) | 3200 (0x0C80) | - | - | `MNotSaved` |
| `m_fInitHUD` | [boolean](/cs2/api_reference/lua/base#boolean) | 3208 (0x0C88) | - | - | - |
| `m_pExpresser` | [CAI\_Expresser](/cs2/dumped_data/schema/server/CAI_Expresser)? | 3216 (0x0C90) | - | - | - |
| `m_hController` | [value.View](/cs2/api_reference/engine/value#valueview) | 3224 (0x0C98) | - | - | - |
| `m_hDefaultController` | [value.View](/cs2/api_reference/engine/value#valueview) | 3228 (0x0C9C) | - | - | - |
| `m_fHltvReplayDelay` | [number](/cs2/api_reference/lua/base#number) | 3236 (0x0CA4) | - | - | `MNotSaved` |
| `m_fHltvReplayEnd` | [number](/cs2/api_reference/lua/base#number) | 3240 (0x0CA8) | - | - | `MNotSaved` |
| `m_iHltvReplayEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 3244 (0x0CAC) | - | - | `MNotSaved` |
| `m_sndOpvarLatchData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[sndopvarlatchdata\_t](/cs2/dumped_data/schema/server/sndopvarlatchdata_t)&gt; | 3248 (0x0CB0) | - | - | - |

## Inherited Fields From CCSPlayerPawnBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CTouchExpansionComponent` | [CTouchExpansionComponent](/cs2/dumped_data/schema/server/CTouchExpansionComponent) | 3296 (0x0CE0) | - | - | - |
| `m_pPingServices` | [CCSPlayer\_PingServices](/cs2/dumped_data/schema/server/CCSPlayer_PingServices)? | 3376 (0x0D30) | - | - | - |
| `m_blindUntilTime` | [number](/cs2/api_reference/lua/base#number) | 3384 (0x0D38) | - | - | - |
| `m_blindStartTime` | [number](/cs2/api_reference/lua/base#number) | 3388 (0x0D3C) | - | - | - |
| `m_iPlayerState` | [CSPlayerState](/cs2/dumped_data/schema/server/CSPlayerState) | 3392 (0x0D40) | - | - | - |
| `m_bRespawning` | [boolean](/cs2/api_reference/lua/base#boolean) | 3568 (0x0DF0) | - | - | - |
| `m_bHasMovedSinceSpawn` | [boolean](/cs2/api_reference/lua/base#boolean) | 3569 (0x0DF1) | - | - | - |
| `m_iNumSpawns` | [number](/cs2/api_reference/lua/base#number) | 3572 (0x0DF4) | - | - | - |
| `m_flIdleTimeSinceLastAction` | [number](/cs2/api_reference/lua/base#number) | 3580 (0x0DFC) | - | - | - |
| `m_fNextRadarUpdateTime` | [number](/cs2/api_reference/lua/base#number) | 3584 (0x0E00) | - | - | - |
| `m_flFlashDuration` | [number](/cs2/api_reference/lua/base#number) | 3588 (0x0E04) | - | - | - |
| `m_flFlashMaxAlpha` | [number](/cs2/api_reference/lua/base#number) | 3592 (0x0E08) | - | - | - |
| `m_flProgressBarStartTime` | [number](/cs2/api_reference/lua/base#number) | 3596 (0x0E0C) | - | - | - |
| `m_iProgressBarDuration` | [number](/cs2/api_reference/lua/base#number) | 3600 (0x0E10) | - | - | - |
| `m_hOriginalController` | [value.View](/cs2/api_reference/engine/value#valueview) | 3604 (0x0E14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBot](/cs2/dumped_data/schema/server/CBot) | `m_pPlayer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_noiseSource` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | class | - |

