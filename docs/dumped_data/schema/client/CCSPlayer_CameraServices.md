> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_CameraServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_CameraServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `848 (0x0350)`
- Size bytes: `848`
- Parent: `CCSPlayerBase_CameraServices`
- Inherited fields: `28`
- Product: Counter-Strike 2

## Inheritance

- [CCSPlayerBase\_CameraServices](/cs2/dumped_data/schema/client/CCSPlayerBase_CameraServices) (class)
- [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flDeathCamTilt` | [number](/cs2/api_reference/lua/base#number) | 688 (0x02B0) | - | - | - |
| `m_hDeathCamBounds` | [C\_PointDeathcamBounds](/cs2/dumped_data/schema/client/C_PointDeathcamBounds)? | 692 (0x02B4) | - | - | - |
| `m_bDeathCamBoundsSearched` | [boolean](/cs2/api_reference/lua/base#boolean) | 696 (0x02B8) | - | - | - |
| `m_vClientScopeInaccuracy` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 704 (0x02C0) | - | - | - |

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
| `m_PlayerFog` | [C\_fogplayerparams\_t](/cs2/dumped_data/schema/client/C_fogplayerparams_t) | 96 (0x60) | - | - | - |
| `m_hColorCorrectionCtrl` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 160 (0xA0) | - | - | - |
| `m_hViewEntity` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 164 (0xA4) | - | - | - |
| `m_hTonemapController` | [C\_TonemapController2](/cs2/dumped_data/schema/client/C_TonemapController2)? | 168 (0xA8) | - | - | - |
| `m_audio` | [audioparams\_t](/cs2/dumped_data/schema/client/audioparams_t) | 176 (0xB0) | - | - | - |
| `m_PostProcessingVolumes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_PostProcessingVolume](/cs2/dumped_data/schema/client/C_PostProcessingVolume)&gt; | 296 (0x0128) | - | - | - |
| `m_flOldPlayerZ` | [number](/cs2/api_reference/lua/base#number) | 320 (0x0140) | - | - | - |
| `m_flOldPlayerViewOffsetZ` | [number](/cs2/api_reference/lua/base#number) | 324 (0x0144) | - | - | - |
| `m_CurrentFog` | [fogparams\_t](/cs2/dumped_data/schema/client/fogparams_t) | 328 (0x0148) | - | - | - |
| `m_hOldFogController` | [C\_FogController](/cs2/dumped_data/schema/client/C_FogController)? | 432 (0x01B0) | - | - | - |
| `m_bOverrideFogColor` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[boolean](/cs2/api_reference/lua/base#boolean), 5&gt; | 436 (0x01B4) | - | - | - |
| `m_OverrideFogColor` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Color](/cs2/api_reference/mathlib/color#color-1), 5&gt; | 444 (0x01BC) | - | - | - |
| `m_bOverrideFogStartEnd` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[boolean](/cs2/api_reference/lua/base#boolean), 5&gt; | 464 (0x01D0) | - | - | - |
| `m_fOverrideFogStart` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 5&gt; | 472 (0x01D8) | - | - | - |
| `m_fOverrideFogEnd` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 5&gt; | 492 (0x01EC) | - | - | - |
| `m_hActivePostProcessingVolume` | [C\_PostProcessingVolume](/cs2/dumped_data/schema/client/C_PostProcessingVolume)? | 512 (0x0200) | - | - | - |
| `m_angDemoViewAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 520 (0x0208) | - | - | - |

## Inherited Fields From CCSPlayerBase\_CameraServices

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iFOV` | [number](/cs2/api_reference/lua/base#number) | 664 (0x0298) | - | - | - |
| `m_iFOVStart` | [number](/cs2/api_reference/lua/base#number) | 668 (0x029C) | - | - | - |
| `m_flFOVTime` | [number](/cs2/api_reference/lua/base#number) | 672 (0x02A0) | - | - | - |
| `m_flFOVRate` | [number](/cs2/api_reference/lua/base#number) | 676 (0x02A4) | - | - | - |
| `m_hZoomOwner` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 680 (0x02A8) | - | - | - |
| `m_flLastShotFOV` | [number](/cs2/api_reference/lua/base#number) | 684 (0x02AC) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pCameraServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_CameraServices](/cs2/dumped_data/schema/server/CCSPlayer_CameraServices) | class | - |

