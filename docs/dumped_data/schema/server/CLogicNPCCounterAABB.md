> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CLogicNPCCounterAABB"
navbar: dynamic
asidebar: hide
---
# CLogicNPCCounterAABB

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1880 (0x0758)`
- Size bytes: `1880`
- Parent: `CLogicNPCCounter`
- Inherited fields: `136`
- Product: Counter-Strike 2

## Inheritance

- [CLogicNPCCounter](/cs2/dumped_data/schema/server/CLogicNPCCounter) (class)
- [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) (class)
- [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) (class)
- [Entity](/cs2/api_reference/engine/entity#entity-1) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vDistanceOuterMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1832 (0x0728) | - | - | - |
| `m_vDistanceOuterMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1844 (0x0734) | - | - | - |
| `m_vOuterMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1856 (0x0740) | - | - | - |
| `m_vOuterMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1868 (0x074C) | - | - | - |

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

## Inherited Fields From CLogicNPCCounter

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OnMinCountAll` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1192 (0x04A8) | - | - | - |
| `m_OnMaxCountAll` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1216 (0x04C0) | - | - | - |
| `m_OnFactorAll` | [value.View](/cs2/api_reference/engine/value#valueview) | 1240 (0x04D8) | - | - | - |
| `m_OnMinPlayerDistAll` | [value.View](/cs2/api_reference/engine/value#valueview) | 1272 (0x04F8) | - | - | - |
| `m_OnMinCount_1` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1304 (0x0518) | - | - | - |
| `m_OnMaxCount_1` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1328 (0x0530) | - | - | - |
| `m_OnFactor_1` | [value.View](/cs2/api_reference/engine/value#valueview) | 1352 (0x0548) | - | - | - |
| `m_OnMinPlayerDist_1` | [value.View](/cs2/api_reference/engine/value#valueview) | 1384 (0x0568) | - | - | - |
| `m_OnMinCount_2` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1416 (0x0588) | - | - | - |
| `m_OnMaxCount_2` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1440 (0x05A0) | - | - | - |
| `m_OnFactor_2` | [value.View](/cs2/api_reference/engine/value#valueview) | 1464 (0x05B8) | - | - | - |
| `m_OnMinPlayerDist_2` | [value.View](/cs2/api_reference/engine/value#valueview) | 1496 (0x05D8) | - | - | - |
| `m_OnMinCount_3` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1528 (0x05F8) | - | - | - |
| `m_OnMaxCount_3` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 1552 (0x0610) | - | - | - |
| `m_OnFactor_3` | [value.View](/cs2/api_reference/engine/value#valueview) | 1576 (0x0628) | - | - | - |
| `m_OnMinPlayerDist_3` | [value.View](/cs2/api_reference/engine/value#valueview) | 1608 (0x0648) | - | - | - |
| `m_hSource` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 1640 (0x0668) | - | - | - |
| `m_iszSourceEntityName` | [string](/cs2/api_reference/lua/base#string) | 1648 (0x0670) | - | - | - |
| `m_flDistanceMax` | [number](/cs2/api_reference/lua/base#number) | 1656 (0x0678) | - | - | - |
| `m_bDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 1660 (0x067C) | - | - | - |
| `m_nMinCountAll` | [number](/cs2/api_reference/lua/base#number) | 1664 (0x0680) | - | - | - |
| `m_nMaxCountAll` | [number](/cs2/api_reference/lua/base#number) | 1668 (0x0684) | - | - | - |
| `m_nMinFactorAll` | [number](/cs2/api_reference/lua/base#number) | 1672 (0x0688) | - | - | - |
| `m_nMaxFactorAll` | [number](/cs2/api_reference/lua/base#number) | 1676 (0x068C) | - | - | - |
| `m_iszNPCClassname_1` | [string](/cs2/api_reference/lua/base#string) | 1688 (0x0698) | - | - | - |
| `m_nNPCState_1` | [number](/cs2/api_reference/lua/base#number) | 1696 (0x06A0) | - | - | - |
| `m_bInvertState_1` | [boolean](/cs2/api_reference/lua/base#boolean) | 1700 (0x06A4) | - | - | - |
| `m_nMinCount_1` | [number](/cs2/api_reference/lua/base#number) | 1704 (0x06A8) | - | - | - |
| `m_nMaxCount_1` | [number](/cs2/api_reference/lua/base#number) | 1708 (0x06AC) | - | - | - |
| `m_nMinFactor_1` | [number](/cs2/api_reference/lua/base#number) | 1712 (0x06B0) | - | - | - |
| `m_nMaxFactor_1` | [number](/cs2/api_reference/lua/base#number) | 1716 (0x06B4) | - | - | - |
| `m_flDefaultDist_1` | [number](/cs2/api_reference/lua/base#number) | 1724 (0x06BC) | - | - | - |
| `m_iszNPCClassname_2` | [string](/cs2/api_reference/lua/base#string) | 1728 (0x06C0) | - | - | - |
| `m_nNPCState_2` | [number](/cs2/api_reference/lua/base#number) | 1736 (0x06C8) | - | - | - |
| `m_bInvertState_2` | [boolean](/cs2/api_reference/lua/base#boolean) | 1740 (0x06CC) | - | - | - |
| `m_nMinCount_2` | [number](/cs2/api_reference/lua/base#number) | 1744 (0x06D0) | - | - | - |
| `m_nMaxCount_2` | [number](/cs2/api_reference/lua/base#number) | 1748 (0x06D4) | - | - | - |
| `m_nMinFactor_2` | [number](/cs2/api_reference/lua/base#number) | 1752 (0x06D8) | - | - | - |
| `m_nMaxFactor_2` | [number](/cs2/api_reference/lua/base#number) | 1756 (0x06DC) | - | - | - |
| `m_flDefaultDist_2` | [number](/cs2/api_reference/lua/base#number) | 1764 (0x06E4) | - | - | - |
| `m_iszNPCClassname_3` | [string](/cs2/api_reference/lua/base#string) | 1768 (0x06E8) | - | - | - |
| `m_nNPCState_3` | [number](/cs2/api_reference/lua/base#number) | 1776 (0x06F0) | - | - | - |
| `m_bInvertState_3` | [boolean](/cs2/api_reference/lua/base#boolean) | 1780 (0x06F4) | - | - | - |
| `m_nMinCount_3` | [number](/cs2/api_reference/lua/base#number) | 1784 (0x06F8) | - | - | - |
| `m_nMaxCount_3` | [number](/cs2/api_reference/lua/base#number) | 1788 (0x06FC) | - | - | - |
| `m_nMinFactor_3` | [number](/cs2/api_reference/lua/base#number) | 1792 (0x0700) | - | - | - |
| `m_nMaxFactor_3` | [number](/cs2/api_reference/lua/base#number) | 1796 (0x0704) | - | - | - |
| `m_flDefaultDist_3` | [number](/cs2/api_reference/lua/base#number) | 1804 (0x070C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CLogicNPCCounterOBB](/cs2/dumped_data/schema/server/CLogicNPCCounterOBB) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CLogicNPCCounterAABB](/deadlock/dumped_data/schema/server/CLogicNPCCounterAABB) | class | differs |

