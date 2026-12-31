> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CountdownTimer"
navbar: dynamic
asidebar: hide
---
# CountdownTimer

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_duration` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_timestamp` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_timescale` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBtActionAim](/cs2/dumped_data/schema/server/CBtActionAim) | `m_AimTimer` | server | - |
| [CBtActionAim](/cs2/dumped_data/schema/server/CBtActionAim) | `m_SniperHoldTimer` | server | - |
| [CBtActionAim](/cs2/dumped_data/schema/server/CBtActionAim) | `m_FocusIntervalTimer` | server | - |
| [CBtActionCombatPositioning](/cs2/dumped_data/schema/server/CBtActionCombatPositioning) | `m_ActionTimer` | server | - |
| [CBtActionMoveTo](/cs2/dumped_data/schema/server/CBtActionMoveTo) | `m_CheckApproximateCornersTimer` | server | - |
| [CBtActionMoveTo](/cs2/dumped_data/schema/server/CBtActionMoveTo) | `m_CheckHighPriorityItem` | server | - |
| [CBtActionMoveTo](/cs2/dumped_data/schema/server/CBtActionMoveTo) | `m_RepathTimer` | server | - |
| [CBtActionParachutePositioning](/cs2/dumped_data/schema/server/CBtActionParachutePositioning) | `m_ActionTimer` | server | - |
| [CBtNodeConditionInactive](/cs2/dumped_data/schema/server/CBtNodeConditionInactive) | `m_SensorInactivityTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_updateTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_collisionStuckTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_activityTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_moveRateThrottleTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_startleTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_vocalizeTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_reuseTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_jumpTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_repathTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_followMinuteTimer` | server | - |
| [CChicken](/cs2/dumped_data/schema/server/CChicken) | `m_BlockDirectionTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_rogueTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_surpriseTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_hurryTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_alertTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_sneakTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_panicTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_repathTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_avoidFriendTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_politeTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_mustRunTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_waitTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_updateTravelDistanceTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_inhibitWaitingForHostageTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_waitForHostageTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_noiseBendTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_tossGrenadeTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_isAvoidingGrenade` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_ignoreEnemiesTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_zoomTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_lookForWeaponsOnGroundTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_sawEnemySniperTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_wiggleTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_stuckJumpTimer` | server | - |
| [CFish](/cs2/dumped_data/schema/server/CFish) | `m_turnTimer` | server | - |
| [CFish](/cs2/dumped_data/schema/server/CFish) | `m_goTimer` | server | - |
| [CFish](/cs2/dumped_data/schema/server/CFish) | `m_moveTimer` | server | - |
| [CFish](/cs2/dumped_data/schema/server/CFish) | `m_panicTimer` | server | - |
| [CFish](/cs2/dumped_data/schema/server/CFish) | `m_disperseTimer` | server | - |
| [CFish](/cs2/dumped_data/schema/server/CFish) | `m_proximityTimer` | server | - |
| [CFishPool](/cs2/dumped_data/schema/server/CFishPool) | `m_visTimer` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_reuseTimer` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_jumpTimer` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_repathTimer` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_inhibitDoorTimer` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_inhibitObstacleAvoidanceTimer` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_wiggleTimer` | server | - |
| [CInferno](/cs2/dumped_data/schema/server/CInferno) | `m_damageTimer` | server | - |
| [CInferno](/cs2/dumped_data/schema/server/CInferno) | `m_damageRampTimer` | server | - |
| [CInferno](/cs2/dumped_data/schema/server/CInferno) | `m_BookkeepingTimer` | server | - |
| [CInferno](/cs2/dumped_data/schema/server/CInferno) | `m_NextSpreadTimer` | server | - |
| [CTriggerFan](/cs2/dumped_data/schema/server/CTriggerFan) | `m_RampTimer` | server | - |
| [CVoteController](/cs2/dumped_data/schema/server/CVoteController) | `m_acceptingVotesTimer` | server | - |
| [CVoteController](/cs2/dumped_data/schema/server/CVoteController) | `m_executeCommandTimer` | server | - |
| [CVoteController](/cs2/dumped_data/schema/server/CVoteController) | `m_resetVoteTimer` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CountdownTimer](/cs2/dumped_data/schema/client/CountdownTimer) | class | - |
| Deadlock | server | [CountdownTimer](/deadlock/dumped_data/schema/server/CountdownTimer) | class | differs |

