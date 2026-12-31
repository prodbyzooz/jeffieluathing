> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerAnimationState"
navbar: dynamic
asidebar: hide
---
# CCSPlayerAnimationState

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `224 (0xE0)`
- Size bytes: `224`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_currentMoveType` | [CCSPlayerAnimationState.MoveType\_t](/cs2/dumped_data/schema/server/CCSPlayerAnimationState::MoveType_t) | 24 (0x18) | - | - | - |
| `m_groundMoveState` | [CCSPlayerAnimationState.GroundMoveState\_t](/cs2/dumped_data/schema/server/CCSPlayerAnimationState::GroundMoveState_t) | 25 (0x19) | - | - | - |
| `m_groundActionDirection` | [CCSPlayerAnimationState.Direction\_t](/cs2/dumped_data/schema/server/CCSPlayerAnimationState::Direction_t) | 26 (0x1A) | - | - | - |
| `m_airAction` | [CCSPlayerAnimationState.AirAction\_t](/cs2/dumped_data/schema/server/CCSPlayerAnimationState::AirAction_t) | 27 (0x1B) | - | - | - |
| `m_bWasOnGroundLastUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 28 (0x1C) | - | - | - |
| `m_bWasStationaryLastUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 29 (0x1D) | - | - | - |
| `m_actionStartTick` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_staticAimTimerStartTick` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_plantAndTurnStartTick` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flTurnOnSpotAngle` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flPreviousAimYaw` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flPreviousHorizontalSpeed` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flFootIKOffsetLeft` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flFootIKOffsetRight` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flWeaponDropPercentageDueToMovement` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flWeaponDropSmoothDampVelocity` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/client/CCSPlayer_MovementServices) | `m_AnimationState` | client | - |
| [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/server/CCSPlayer_MovementServices) | `m_AnimationState` | server | - |

