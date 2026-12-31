> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_CameraServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_CameraServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `376 (0x0178)`
- Size bytes: `376`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecCsViewPunchAngle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 72 (0x48) | - | - | - |
| `m_nCsViewPunchAngleTick` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_flCsViewPunchAngleTickRatio` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_PlayerFog` | [fogplayerparams\_t](/cs2/dumped_data/schema/server/fogplayerparams_t) | 96 (0x60) | - | - | - |
| `m_hColorCorrectionCtrl` | [value.View](/cs2/api_reference/engine/value#valueview) | 160 (0xA0) | - | - | - |
| `m_hViewEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 164 (0xA4) | - | - | - |
| `m_hTonemapController` | [value.View](/cs2/api_reference/engine/value#valueview) | 168 (0xA8) | - | - | - |
| `m_audio` | [audioparams\_t](/cs2/dumped_data/schema/server/audioparams_t) | 176 (0xB0) | - | - | - |
| `m_PostProcessingVolumes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 296 (0x0128) | - | - | - |
| `m_flOldPlayerZ` | [number](/cs2/api_reference/lua/base#number) | 320 (0x0140) | - | - | - |
| `m_flOldPlayerViewOffsetZ` | [number](/cs2/api_reference/lua/base#number) | 324 (0x0144) | - | - | - |
| `m_hTriggerSoundscapeList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 352 (0x0160) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_pCameraServices` | server | - |
| [CCSPlayerBase\_CameraServices](/cs2/dumped_data/schema/server/CCSPlayerBase_CameraServices) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices) | class | - |
| Deadlock | server | [CPlayer\_CameraServices](/deadlock/dumped_data/schema/server/CPlayer_CameraServices) | class | differs |

