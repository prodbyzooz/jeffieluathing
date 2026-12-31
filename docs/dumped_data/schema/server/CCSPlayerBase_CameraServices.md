> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerBase_CameraServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerBase\_CameraServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `432 (0x01B0)`
- Size bytes: `432`
- Parent: `CPlayer_CameraServices`
- Inherited fields: `14`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_CameraServices](/cs2/dumped_data/schema/server/CPlayer_CameraServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iFOV` | [number](/cs2/api_reference/lua/base#number) | 376 (0x0178) | - | - | - |
| `m_iFOVStart` | [number](/cs2/api_reference/lua/base#number) | 380 (0x017C) | - | - | - |
| `m_flFOVTime` | [number](/cs2/api_reference/lua/base#number) | 384 (0x0180) | - | - | - |
| `m_flFOVRate` | [number](/cs2/api_reference/lua/base#number) | 388 (0x0184) | - | - | - |
| `m_hZoomOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 392 (0x0188) | - | - | - |
| `m_hTriggerFogList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 400 (0x0190) | - | - | - |
| `m_hLastFogTrigger` | [value.View](/cs2/api_reference/engine/value#valueview) | 424 (0x01A8) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_CameraServices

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

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSObserver\_CameraServices](/cs2/dumped_data/schema/server/CCSObserver_CameraServices) | - | server | class |
| [CCSPlayer\_CameraServices](/cs2/dumped_data/schema/server/CCSPlayer_CameraServices) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerBase\_CameraServices](/cs2/dumped_data/schema/client/CCSPlayerBase_CameraServices) | class | - |

