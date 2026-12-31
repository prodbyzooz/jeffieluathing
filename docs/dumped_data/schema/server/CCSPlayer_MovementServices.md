> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_MovementServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_MovementServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `4064 (0x0FE0)`
- Size bytes: `4064`
- Parent: `CPlayer_MovementServices_Humanoid`
- Inherited fields: `27`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_MovementServices\_Humanoid](/cs2/dumped_data/schema/server/CPlayer_MovementServices_Humanoid) (class)
- [CPlayer\_MovementServices](/cs2/dumped_data/schema/server/CPlayer_MovementServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_AnimationState` | [CCSPlayerAnimationState](/cs2/dumped_data/schema/server/CCSPlayerAnimationState) | 784 (0x0310) | - | - | - |
| `m_bUsingGroundTopologyOffset` | [boolean](/cs2/api_reference/lua/base#boolean) | 1008 (0x03F0) | - | - | - |
| `m_flUsingGroundTopologyOffsetTransitionSmoothing` | [number](/cs2/api_reference/lua/base#number) | 1012 (0x03F4) | - | - | - |
| `m_vecLadderNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1016 (0x03F8) | - | - | - |
| `m_nLadderSurfacePropIndex` | [number](/cs2/api_reference/lua/base#number) | 1028 (0x0404) | - | - | - |
| `m_bDucked` | [boolean](/cs2/api_reference/lua/base#boolean) | 1032 (0x0408) | - | - | - |
| `m_flDuckAmount` | [number](/cs2/api_reference/lua/base#number) | 1036 (0x040C) | - | - | - |
| `m_flDuckSpeed` | [number](/cs2/api_reference/lua/base#number) | 1040 (0x0410) | - | - | - |
| `m_bDuckOverride` | [boolean](/cs2/api_reference/lua/base#boolean) | 1044 (0x0414) | - | - | - |
| `m_bDesiresDuck` | [boolean](/cs2/api_reference/lua/base#boolean) | 1045 (0x0415) | - | - | - |
| `m_bDucking` | [boolean](/cs2/api_reference/lua/base#boolean) | 1046 (0x0416) | - | - | - |
| `m_flDuckRootOffset` | [number](/cs2/api_reference/lua/base#number) | 1048 (0x0418) | - | - | - |
| `m_flDuckViewOffset` | [number](/cs2/api_reference/lua/base#number) | 1052 (0x041C) | - | - | - |
| `m_flLastDuckTime` | [number](/cs2/api_reference/lua/base#number) | 1056 (0x0420) | - | - | - |
| `m_flBombPlantViewOffset` | [number](/cs2/api_reference/lua/base#number) | 1060 (0x0424) | - | - | - |
| `m_vecLastPositionAtFullCrouchSpeed` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 1072 (0x0430) | - | - | - |
| `m_duckUntilOnGround` | [boolean](/cs2/api_reference/lua/base#boolean) | 1080 (0x0438) | - | - | - |
| `m_bHasWalkMovedSinceLastJump` | [boolean](/cs2/api_reference/lua/base#boolean) | 1081 (0x0439) | - | - | - |
| `m_bInStuckTest` | [boolean](/cs2/api_reference/lua/base#boolean) | 1082 (0x043A) | - | - | - |
| `m_nTraceCount` | [number](/cs2/api_reference/lua/base#number) | 1608 (0x0648) | - | - | - |
| `m_StuckLast` | [number](/cs2/api_reference/lua/base#number) | 1612 (0x064C) | - | - | - |
| `m_bSpeedCropped` | [boolean](/cs2/api_reference/lua/base#boolean) | 1616 (0x0650) | - | - | - |
| `m_nOldWaterLevel` | [number](/cs2/api_reference/lua/base#number) | 1620 (0x0654) | - | - | - |
| `m_flWaterEntryTime` | [number](/cs2/api_reference/lua/base#number) | 1624 (0x0658) | - | - | - |
| `m_vecForward` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1628 (0x065C) | - | - | - |
| `m_vecLeft` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1640 (0x0668) | - | - | - |
| `m_vecUp` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1652 (0x0674) | - | - | - |
| `m_nGameCodeHasMovedPlayerAfterCommand` | [number](/cs2/api_reference/lua/base#number) | 1664 (0x0680) | - | - | - |
| `m_bMadeFootstepNoise` | [boolean](/cs2/api_reference/lua/base#boolean) | 1668 (0x0684) | - | - | - |
| `m_iFootsteps` | [number](/cs2/api_reference/lua/base#number) | 1672 (0x0688) | - | - | - |
| `m_fStashGrenadeParameterWhen` | [number](/cs2/api_reference/lua/base#number) | 1676 (0x068C) | - | - | - |
| `m_bUseFrictionStashedSpeed` | [boolean](/cs2/api_reference/lua/base#boolean) | 1680 (0x0690) | - | - | - |
| `m_flUseFrictionStashedSpeedUntilFrac` | [number](/cs2/api_reference/lua/base#number) | 1684 (0x0694) | - | - | - |
| `m_flFrictionStashedSpeed` | [number](/cs2/api_reference/lua/base#number) | 1688 (0x0698) | - | - | - |
| `m_flStamina` | [number](/cs2/api_reference/lua/base#number) | 1692 (0x069C) | - | - | - |
| `m_flHeightAtJumpStart` | [number](/cs2/api_reference/lua/base#number) | 1696 (0x06A0) | - | - | - |
| `m_flMaxJumpHeightThisJump` | [number](/cs2/api_reference/lua/base#number) | 1700 (0x06A4) | - | - | - |
| `m_flMaxJumpHeightLastJump` | [number](/cs2/api_reference/lua/base#number) | 1704 (0x06A8) | - | - | - |
| `m_flStaminaAtJumpStart` | [number](/cs2/api_reference/lua/base#number) | 1708 (0x06AC) | - | - | - |
| `m_flVelMulAtJumpStart` | [number](/cs2/api_reference/lua/base#number) | 1712 (0x06B0) | - | - | - |
| `m_flAccumulatedJumpError` | [number](/cs2/api_reference/lua/base#number) | 1716 (0x06B4) | - | - | - |
| `m_LegacyJump` | [CCSPlayerLegacyJump](/cs2/dumped_data/schema/server/CCSPlayerLegacyJump) | 1720 (0x06B8) | - | - | - |
| `m_ModernJump` | [CCSPlayerModernJump](/cs2/dumped_data/schema/server/CCSPlayerModernJump) | 1744 (0x06D0) | - | - | - |
| `m_nLastJumpTick` | [number](/cs2/api_reference/lua/base#number) | 1800 (0x0708) | - | - | - |
| `m_flLastJumpFrac` | [number](/cs2/api_reference/lua/base#number) | 1804 (0x070C) | - | - | - |
| `m_flLastJumpVelocityZ` | [number](/cs2/api_reference/lua/base#number) | 1808 (0x0710) | - | - | - |
| `m_bJumpApexPending` | [boolean](/cs2/api_reference/lua/base#boolean) | 1812 (0x0714) | - | - | - |
| `m_flTicksSinceLastSurfingDetected` | [number](/cs2/api_reference/lua/base#number) | 1816 (0x0718) | - | - | - |
| `m_vecWalkWishVel` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 1960 (0x07A8) | - | - | - |
| `m_bHasEverProcessedCommand` | [boolean](/cs2/api_reference/lua/base#boolean) | 4048 (0x0FD0) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_MovementServices

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nImpulse` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nButtons` | [CInButtonState](/cs2/dumped_data/schema/server/CInButtonState) | 80 (0x50) | - | - | `MNotSaved` |
| `m_nQueuedButtonDownMask` | [integer](/cs2/api_reference/lua/base#integer) | 112 (0x70) | - | - | - |
| `m_nQueuedButtonChangeMask` | [integer](/cs2/api_reference/lua/base#integer) | 120 (0x78) | - | - | - |
| `m_nButtonDoublePressed` | [integer](/cs2/api_reference/lua/base#integer) | 128 (0x80) | - | - | - |
| `m_pButtonPressedCmdNumber` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 64&gt; | 136 (0x88) | - | - | `MNotSaved` |
| `m_nLastCommandNumberProcessed` | [number](/cs2/api_reference/lua/base#number) | 392 (0x0188) | - | - | `MNotSaved` |
| `m_nToggleButtonDownMask` | [integer](/cs2/api_reference/lua/base#integer) | 400 (0x0190) | - | - | - |
| `m_flCmdForwardMove` | [number](/cs2/api_reference/lua/base#number) | 416 (0x01A0) | - | - | - |
| `m_flCmdLeftMove` | [number](/cs2/api_reference/lua/base#number) | 420 (0x01A4) | - | - | - |
| `m_flCmdUpMove` | [number](/cs2/api_reference/lua/base#number) | 424 (0x01A8) | - | - | - |
| `m_flMaxspeed` | [number](/cs2/api_reference/lua/base#number) | 428 (0x01AC) | - | - | - |
| `m_arrForceSubtickMoveWhen` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 432 (0x01B0) | - | - | - |
| `m_flForwardMove` | [number](/cs2/api_reference/lua/base#number) | 448 (0x01C0) | - | - | - |
| `m_flLeftMove` | [number](/cs2/api_reference/lua/base#number) | 452 (0x01C4) | - | - | - |
| `m_flUpMove` | [number](/cs2/api_reference/lua/base#number) | 456 (0x01C8) | - | - | - |
| `m_vecLastMovementImpulses` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 460 (0x01CC) | - | - | - |
| `m_vecOldViewAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 576 (0x0240) | - | - | - |

## Inherited Fields From CPlayer\_MovementServices\_Humanoid

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStepSoundTime` | [number](/cs2/api_reference/lua/base#number) | 600 (0x0258) | - | - | - |
| `m_flFallVelocity` | [number](/cs2/api_reference/lua/base#number) | 604 (0x025C) | - | - | - |
| `m_groundNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 608 (0x0260) | - | - | `MNotSaved` |
| `m_flSurfaceFriction` | [number](/cs2/api_reference/lua/base#number) | 620 (0x026C) | - | - | - |
| `m_surfaceProps` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 624 (0x0270) | - | - | `MNotSaved` |
| `m_nStepside` | [number](/cs2/api_reference/lua/base#number) | 640 (0x0280) | - | - | - |
| `m_vecSmoothedVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 644 (0x0284) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/client/CCSPlayer_MovementServices) | class | - |

