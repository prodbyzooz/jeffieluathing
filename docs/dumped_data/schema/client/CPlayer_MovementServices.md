> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_MovementServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_MovementServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `600 (0x0258)`
- Size bytes: `600`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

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

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BasePlayerPawn](/cs2/dumped_data/schema/client/C_BasePlayerPawn) | `m_pMovementServices` | client | - |
| [CCSObserver\_MovementServices](/cs2/dumped_data/schema/client/CCSObserver_MovementServices) | - | client | class |
| [CPlayer\_MovementServices\_Humanoid](/cs2/dumped_data/schema/client/CPlayer_MovementServices_Humanoid) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CPlayer\_MovementServices](/cs2/dumped_data/schema/server/CPlayer_MovementServices) | class | - |
| Deadlock | client | [CPlayer\_MovementServices](/deadlock/dumped_data/schema/client/CPlayer_MovementServices) | class | differs |

