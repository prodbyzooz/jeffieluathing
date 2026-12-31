> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_MovementServices_Humanoid"
navbar: dynamic
asidebar: hide
---
# CPlayer\_MovementServices\_Humanoid

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `656 (0x0290)`
- Size bytes: `656`
- Parent: `CPlayer_MovementServices`
- Inherited fields: `20`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_MovementServices](/cs2/dumped_data/schema/server/CPlayer_MovementServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStepSoundTime` | [number](/cs2/api_reference/lua/base#number) | 600 (0x0258) | - | - | - |
| `m_flFallVelocity` | [number](/cs2/api_reference/lua/base#number) | 604 (0x025C) | - | - | - |
| `m_groundNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 608 (0x0260) | - | - | `MNotSaved` |
| `m_flSurfaceFriction` | [number](/cs2/api_reference/lua/base#number) | 620 (0x026C) | - | - | - |
| `m_surfaceProps` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 624 (0x0270) | - | - | `MNotSaved` |
| `m_nStepside` | [number](/cs2/api_reference/lua/base#number) | 640 (0x0280) | - | - | - |
| `m_vecSmoothedVelocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 644 (0x0284) | - | - | - |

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

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/server/CCSPlayer_MovementServices) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPlayer\_MovementServices\_Humanoid](/cs2/dumped_data/schema/client/CPlayer_MovementServices_Humanoid) | class | - |
| Deadlock | server | [CPlayer\_MovementServices\_Humanoid](/deadlock/dumped_data/schema/server/CPlayer_MovementServices_Humanoid) | class | differs |

