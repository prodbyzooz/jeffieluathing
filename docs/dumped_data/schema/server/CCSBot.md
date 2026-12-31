> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSBot"
navbar: dynamic
asidebar: hide
---
# CCSBot

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24120 (0x5E38)`
- Size bytes: `24120`
- Parent: `CBot`
- Inherited fields: `13`
- Product: Counter-Strike 2

## Inheritance

- [CBot](/cs2/dumped_data/schema/server/CBot) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_eyePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 264 (0x0108) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 276 (0x0114) | - | - | - |
| `m_combatRange` | [number](/cs2/api_reference/lua/base#number) | 340 (0x0154) | - | - | - |
| `m_isRogue` | [boolean](/cs2/api_reference/lua/base#boolean) | 344 (0x0158) | - | - | - |
| `m_rogueTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 352 (0x0160) | - | - | - |
| `m_diedLastRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 380 (0x017C) | - | - | - |
| `m_safeTime` | [number](/cs2/api_reference/lua/base#number) | 384 (0x0180) | - | - | - |
| `m_wasSafe` | [boolean](/cs2/api_reference/lua/base#boolean) | 388 (0x0184) | - | - | - |
| `m_blindFire` | [boolean](/cs2/api_reference/lua/base#boolean) | 396 (0x018C) | - | - | - |
| `m_surpriseTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 400 (0x0190) | - | - | - |
| `m_bAllowActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 424 (0x01A8) | - | - | - |
| `m_isFollowing` | [boolean](/cs2/api_reference/lua/base#boolean) | 425 (0x01A9) | - | - | - |
| `m_leader` | [value.View](/cs2/api_reference/engine/value#valueview) | 428 (0x01AC) | - | - | - |
| `m_followTimestamp` | [number](/cs2/api_reference/lua/base#number) | 432 (0x01B0) | - | - | - |
| `m_allowAutoFollowTime` | [number](/cs2/api_reference/lua/base#number) | 436 (0x01B4) | - | - | - |
| `m_hurryTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 440 (0x01B8) | - | - | - |
| `m_alertTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 464 (0x01D0) | - | - | - |
| `m_sneakTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 488 (0x01E8) | - | - | - |
| `m_panicTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 512 (0x0200) | - | - | - |
| `m_stateTimestamp` | [number](/cs2/api_reference/lua/base#number) | 1480 (0x05C8) | - | - | - |
| `m_isAttacking` | [boolean](/cs2/api_reference/lua/base#boolean) | 1484 (0x05CC) | - | - | - |
| `m_isOpeningDoor` | [boolean](/cs2/api_reference/lua/base#boolean) | 1485 (0x05CD) | - | - | - |
| `m_taskEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 1492 (0x05D4) | - | - | - |
| `m_goalPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1508 (0x05E4) | - | - | - |
| `m_goalEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 1520 (0x05F0) | - | - | - |
| `m_avoid` | [value.View](/cs2/api_reference/engine/value#valueview) | 1524 (0x05F4) | - | - | - |
| `m_avoidTimestamp` | [number](/cs2/api_reference/lua/base#number) | 1528 (0x05F8) | - | - | - |
| `m_isStopping` | [boolean](/cs2/api_reference/lua/base#boolean) | 1532 (0x05FC) | - | - | - |
| `m_hasVisitedEnemySpawn` | [boolean](/cs2/api_reference/lua/base#boolean) | 1533 (0x05FD) | - | - | - |
| `m_stillTimer` | [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) | 1536 (0x0600) | - | - | - |
| `m_bEyeAnglesUnderPathFinderControl` | [boolean](/cs2/api_reference/lua/base#boolean) | 1552 (0x0610) | - | - | - |
| `m_pathIndex` | [number](/cs2/api_reference/lua/base#number) | 20224 (0x4F00) | - | - | - |
| `m_areaEnteredTimestamp` | [number](/cs2/api_reference/lua/base#number) | 20228 (0x4F04) | - | - | - |
| `m_repathTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 20232 (0x4F08) | - | - | - |
| `m_avoidFriendTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 20256 (0x4F20) | - | - | - |
| `m_isFriendInTheWay` | [boolean](/cs2/api_reference/lua/base#boolean) | 20280 (0x4F38) | - | - | - |
| `m_politeTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 20288 (0x4F40) | - | - | - |
| `m_isWaitingBehindFriend` | [boolean](/cs2/api_reference/lua/base#boolean) | 20312 (0x4F58) | - | - | - |
| `m_pathLadderEnd` | [number](/cs2/api_reference/lua/base#number) | 20356 (0x4F84) | - | - | - |
| `m_mustRunTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 20432 (0x4FD0) | - | - | - |
| `m_waitTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 20456 (0x4FE8) | - | - | - |
| `m_updateTravelDistanceTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 20480 (0x5000) | - | - | - |
| `m_playerTravelDistance` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 64&gt; | 20504 (0x5018) | - | - | - |
| `m_travelDistancePhase` | [number](/cs2/api_reference/lua/base#number) | 20760 (0x5118) | - | - | - |
| `m_hostageEscortCount` | [number](/cs2/api_reference/lua/base#number) | 21168 (0x52B0) | - | - | - |
| `m_hostageEscortCountTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21172 (0x52B4) | - | - | - |
| `m_desiredTeam` | [number](/cs2/api_reference/lua/base#number) | 21176 (0x52B8) | - | - | - |
| `m_hasJoined` | [boolean](/cs2/api_reference/lua/base#boolean) | 21180 (0x52BC) | - | - | - |
| `m_isWaitingForHostage` | [boolean](/cs2/api_reference/lua/base#boolean) | 21181 (0x52BD) | - | - | - |
| `m_inhibitWaitingForHostageTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 21184 (0x52C0) | - | - | - |
| `m_waitForHostageTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 21208 (0x52D8) | - | - | - |
| `m_noisePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 21232 (0x52F0) | - | - | - |
| `m_noiseTravelDistance` | [number](/cs2/api_reference/lua/base#number) | 21244 (0x52FC) | - | - | - |
| `m_noiseTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21248 (0x5300) | - | - | - |
| `m_noiseSource` | [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn)? | 21256 (0x5308) | - | - | - |
| `m_noiseBendTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 21280 (0x5320) | - | - | - |
| `m_bentNoisePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 21304 (0x5338) | - | - | - |
| `m_bendNoisePositionValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 21316 (0x5344) | - | - | - |
| `m_lookAroundStateTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21320 (0x5348) | - | - | - |
| `m_lookAheadAngle` | [number](/cs2/api_reference/lua/base#number) | 21324 (0x534C) | - | - | - |
| `m_lookUpAngle` | [number](/cs2/api_reference/lua/base#number) | 21328 (0x5350) | - | - | - |
| `m_forwardAngle` | [number](/cs2/api_reference/lua/base#number) | 21332 (0x5354) | - | - | - |
| `m_inhibitLookAroundTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21336 (0x5358) | - | - | - |
| `m_lookAtSpot` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 21344 (0x5360) | - | - | - |
| `m_lookAtSpotDuration` | [number](/cs2/api_reference/lua/base#number) | 21360 (0x5370) | - | - | - |
| `m_lookAtSpotTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21364 (0x5374) | - | - | - |
| `m_lookAtSpotAngleTolerance` | [number](/cs2/api_reference/lua/base#number) | 21368 (0x5378) | - | - | - |
| `m_lookAtSpotClearIfClose` | [boolean](/cs2/api_reference/lua/base#boolean) | 21372 (0x537C) | - | - | - |
| `m_lookAtSpotAttack` | [boolean](/cs2/api_reference/lua/base#boolean) | 21373 (0x537D) | - | - | - |
| `m_lookAtDesc` | [string](/cs2/api_reference/lua/base#string)? | 21376 (0x5380) | - | - | - |
| `m_peripheralTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21384 (0x5388) | - | - | - |
| `m_approachPointCount` | [number](/cs2/api_reference/lua/base#number) | 21776 (0x5510) | - | - | - |
| `m_approachPointViewPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 21780 (0x5514) | - | - | - |
| `m_viewSteadyTimer` | [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) | 21792 (0x5520) | - | - | - |
| `m_tossGrenadeTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 21816 (0x5538) | - | - | - |
| `m_isAvoidingGrenade` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 21848 (0x5558) | - | - | - |
| `m_spotCheckTimestamp` | [number](/cs2/api_reference/lua/base#number) | 21880 (0x5578) | - | - | - |
| `m_checkedHidingSpotCount` | [number](/cs2/api_reference/lua/base#number) | 22912 (0x5980) | - | - | - |
| `m_lookPitch` | [number](/cs2/api_reference/lua/base#number) | 22916 (0x5984) | - | - | - |
| `m_lookPitchVel` | [number](/cs2/api_reference/lua/base#number) | 22920 (0x5988) | - | - | - |
| `m_lookYaw` | [number](/cs2/api_reference/lua/base#number) | 22924 (0x598C) | - | - | - |
| `m_lookYawVel` | [number](/cs2/api_reference/lua/base#number) | 22928 (0x5990) | - | - | - |
| `m_targetSpot` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 22932 (0x5994) | - | - | - |
| `m_targetSpotVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 22944 (0x59A0) | - | - | - |
| `m_targetSpotPredicted` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 22956 (0x59AC) | - | - | - |
| `m_aimError` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 22968 (0x59B8) | - | - | - |
| `m_aimGoal` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 22980 (0x59C4) | - | - | - |
| `m_targetSpotTime` | [number](/cs2/api_reference/lua/base#number) | 22992 (0x59D0) | - | - | - |
| `m_aimFocus` | [number](/cs2/api_reference/lua/base#number) | 22996 (0x59D4) | - | - | - |
| `m_aimFocusInterval` | [number](/cs2/api_reference/lua/base#number) | 23000 (0x59D8) | - | - | - |
| `m_aimFocusNextUpdate` | [number](/cs2/api_reference/lua/base#number) | 23004 (0x59DC) | - | - | - |
| `m_ignoreEnemiesTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 23016 (0x59E8) | - | - | - |
| `m_enemy` | [value.View](/cs2/api_reference/engine/value#valueview) | 23040 (0x5A00) | - | - | - |
| `m_isEnemyVisible` | [boolean](/cs2/api_reference/lua/base#boolean) | 23044 (0x5A04) | - | - | - |
| `m_visibleEnemyParts` | [number](/cs2/api_reference/lua/base#number) | 23045 (0x5A05) | - | - | - |
| `m_lastEnemyPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 23048 (0x5A08) | - | - | - |
| `m_lastSawEnemyTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23060 (0x5A14) | - | - | - |
| `m_firstSawEnemyTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23064 (0x5A18) | - | - | - |
| `m_currentEnemyAcquireTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23068 (0x5A1C) | - | - | - |
| `m_enemyDeathTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23072 (0x5A20) | - | - | - |
| `m_friendDeathTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23076 (0x5A24) | - | - | - |
| `m_isLastEnemyDead` | [boolean](/cs2/api_reference/lua/base#boolean) | 23080 (0x5A28) | - | - | - |
| `m_nearbyEnemyCount` | [number](/cs2/api_reference/lua/base#number) | 23084 (0x5A2C) | - | - | - |
| `m_bomber` | [value.View](/cs2/api_reference/engine/value#valueview) | 23608 (0x5C38) | - | - | - |
| `m_nearbyFriendCount` | [number](/cs2/api_reference/lua/base#number) | 23612 (0x5C3C) | - | - | - |
| `m_closestVisibleFriend` | [value.View](/cs2/api_reference/engine/value#valueview) | 23616 (0x5C40) | - | - | - |
| `m_closestVisibleHumanFriend` | [value.View](/cs2/api_reference/engine/value#valueview) | 23620 (0x5C44) | - | - | - |
| `m_attentionInterval` | [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) | 23624 (0x5C48) | - | - | - |
| `m_attacker` | [value.View](/cs2/api_reference/engine/value#valueview) | 23640 (0x5C58) | - | - | - |
| `m_attackedTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23644 (0x5C5C) | - | - | - |
| `m_burnedByFlamesTimer` | [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) | 23648 (0x5C60) | - | - | - |
| `m_lastVictimID` | [number](/cs2/api_reference/lua/base#number) | 23664 (0x5C70) | - | - | - |
| `m_isAimingAtEnemy` | [boolean](/cs2/api_reference/lua/base#boolean) | 23668 (0x5C74) | - | - | - |
| `m_isRapidFiring` | [boolean](/cs2/api_reference/lua/base#boolean) | 23669 (0x5C75) | - | - | - |
| `m_equipTimer` | [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) | 23672 (0x5C78) | - | - | - |
| `m_zoomTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 23688 (0x5C88) | - | - | - |
| `m_fireWeaponTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23712 (0x5CA0) | - | - | - |
| `m_lookForWeaponsOnGroundTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 23720 (0x5CA8) | - | - | - |
| `m_bIsSleeping` | [boolean](/cs2/api_reference/lua/base#boolean) | 23744 (0x5CC0) | - | - | - |
| `m_isEnemySniperVisible` | [boolean](/cs2/api_reference/lua/base#boolean) | 23745 (0x5CC1) | - | - | - |
| `m_sawEnemySniperTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 23752 (0x5CC8) | - | - | - |
| `m_enemyQueueIndex` | [number](/cs2/api_reference/lua/base#number) | 23936 (0x5D80) | - | - | - |
| `m_enemyQueueCount` | [number](/cs2/api_reference/lua/base#number) | 23937 (0x5D81) | - | - | - |
| `m_enemyQueueAttendIndex` | [number](/cs2/api_reference/lua/base#number) | 23938 (0x5D82) | - | - | - |
| `m_isStuck` | [boolean](/cs2/api_reference/lua/base#boolean) | 23939 (0x5D83) | - | - | - |
| `m_stuckTimestamp` | [number](/cs2/api_reference/lua/base#number) | 23940 (0x5D84) | - | - | - |
| `m_stuckSpot` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 23944 (0x5D88) | - | - | - |
| `m_wiggleTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 23960 (0x5D98) | - | - | - |
| `m_stuckJumpTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 23984 (0x5DB0) | - | - | - |
| `m_nextCleanupCheckTimestamp` | [number](/cs2/api_reference/lua/base#number) | 24008 (0x5DC8) | - | - | - |
| `m_avgVel` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 10&gt; | 24012 (0x5DCC) | - | - | - |
| `m_avgVelIndex` | [number](/cs2/api_reference/lua/base#number) | 24052 (0x5DF4) | - | - | - |
| `m_avgVelCount` | [number](/cs2/api_reference/lua/base#number) | 24056 (0x5DF8) | - | - | - |
| `m_lastOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24060 (0x5DFC) | - | - | - |
| `m_lastRadioRecievedTimestamp` | [number](/cs2/api_reference/lua/base#number) | 24076 (0x5E0C) | - | - | - |
| `m_lastRadioSentTimestamp` | [number](/cs2/api_reference/lua/base#number) | 24080 (0x5E10) | - | - | - |
| `m_radioSubject` | [value.View](/cs2/api_reference/engine/value#valueview) | 24084 (0x5E14) | - | - | - |
| `m_radioPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24088 (0x5E18) | - | - | - |
| `m_voiceEndTimestamp` | [number](/cs2/api_reference/lua/base#number) | 24100 (0x5E24) | - | - | - |
| `m_lastValidReactionQueueFrame` | [number](/cs2/api_reference/lua/base#number) | 24112 (0x5E30) | - | - | - |

## Inherited Fields From CBot

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pController` | [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController)? | 16 (0x10) | - | - | - |
| `m_pPlayer` | [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn)? | 24 (0x18) | - | - | - |
| `m_bHasSpawned` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |
| `m_id` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_isRunning` | [boolean](/cs2/api_reference/lua/base#boolean) | 192 (0xC0) | - | - | - |
| `m_isCrouching` | [boolean](/cs2/api_reference/lua/base#boolean) | 193 (0xC1) | - | - | - |
| `m_forwardSpeed` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_leftSpeed` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_verticalSpeed` | [number](/cs2/api_reference/lua/base#number) | 204 (0xCC) | - | - | - |
| `m_buttonFlags` | [integer](/cs2/api_reference/lua/base#integer) | 208 (0xD0) | - | - | - |
| `m_jumpTimestamp` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_viewForward` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 220 (0xDC) | - | - | - |
| `m_postureStackIndex` | [number](/cs2/api_reference/lua/base#number) | 248 (0xF8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_pBot` | server | - |

