> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCS2PawnGraphController"
navbar: dynamic
asidebar: hide
---
# CCS2PawnGraphController

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `1400 (0x0578)`
- Size bytes: `1400`
- Parent: `CCS2WeaponGraphController`
- Inherited fields: `21`
- Product: Counter-Strike 2

## Inheritance

- [CCS2WeaponGraphController](/cs2/dumped_data/schema/client/CCS2WeaponGraphController) (class)
- [CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsDefusing` | [value.View](/cs2/api_reference/engine/value#valueview) | 728 (0x02D8) | - | - | - |
| `m_moveType` | [value.View](/cs2/api_reference/engine/value#valueview) | 752 (0x02F0) | - | - | - |
| `m_moveDirectionID` | [value.View](/cs2/api_reference/engine/value#valueview) | 776 (0x0308) | - | - | - |
| `m_flMoveSpeedX` | [value.View](/cs2/api_reference/engine/value#valueview) | 800 (0x0320) | - | - | - |
| `m_flMoveSpeedY` | [value.View](/cs2/api_reference/engine/value#valueview) | 824 (0x0338) | - | - | - |
| `m_flMoveSpeedHorizontal` | [value.View](/cs2/api_reference/engine/value#valueview) | 848 (0x0350) | - | - | - |
| `m_flPreviousMoveSpeedHorizontal` | [value.View](/cs2/api_reference/engine/value#valueview) | 872 (0x0368) | - | - | - |
| `m_flCrouchAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 896 (0x0380) | - | - | - |
| `m_bIsWalking` | [value.View](/cs2/api_reference/engine/value#valueview) | 920 (0x0398) | - | - | - |
| `m_flWeaponDropAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 944 (0x03B0) | - | - | - |
| `m_groundAction` | [value.View](/cs2/api_reference/engine/value#valueview) | 968 (0x03C8) | - | - | - |
| `m_groundActionDirectionID` | [value.View](/cs2/api_reference/engine/value#valueview) | 992 (0x03E0) | - | - | - |
| `m_flGroundTurnAngleOrVelocity` | [value.View](/cs2/api_reference/engine/value#valueview) | 1016 (0x03F8) | - | - | - |
| `m_flLadderCycle` | [value.View](/cs2/api_reference/engine/value#valueview) | 1040 (0x0410) | - | - | - |
| `m_flLadderYaw` | [value.View](/cs2/api_reference/engine/value#valueview) | 1064 (0x0428) | - | - | - |
| `m_flLadderYawBackwards` | [value.View](/cs2/api_reference/engine/value#valueview) | 1088 (0x0440) | - | - | - |
| `m_airAction` | [value.View](/cs2/api_reference/engine/value#valueview) | 1112 (0x0458) | - | - | - |
| `m_flAirHeightAboveGround` | [value.View](/cs2/api_reference/engine/value#valueview) | 1136 (0x0470) | - | - | - |
| `m_leftFootTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 1160 (0x0488) | - | - | - |
| `m_rightFootTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 1184 (0x04A0) | - | - | - |
| `m_flFlashedAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 1208 (0x04B8) | - | - | - |
| `m_flAimPitchAngle` | [value.View](/cs2/api_reference/engine/value#valueview) | 1232 (0x04D0) | - | - | - |
| `m_flAimYawAngle` | [value.View](/cs2/api_reference/engine/value#valueview) | 1256 (0x04E8) | - | - | - |
| `m_flinchHead` | [value.View](/cs2/api_reference/engine/value#valueview) | 1280 (0x0500) | - | - | - |
| `m_flinchHeadRestart` | [value.View](/cs2/api_reference/engine/value#valueview) | 1304 (0x0518) | - | - | - |
| `m_flinchBody` | [value.View](/cs2/api_reference/engine/value#valueview) | 1328 (0x0530) | - | - | - |
| `m_flinchBodyRestart` | [value.View](/cs2/api_reference/engine/value#valueview) | 1352 (0x0548) | - | - | - |
| `m_flinchIsOnFire` | [value.View](/cs2/api_reference/engine/value#valueview) | 1376 (0x0560) | - | - | - |

## Inherited Fields From CAnimGraphControllerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hExternalGraph` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Inherited Fields From CCS2WeaponGraphController

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_action` | [value.View](/cs2/api_reference/engine/value#valueview) | 192 (0xC0) | - | - | - |
| `m_bActionReset` | [value.View](/cs2/api_reference/engine/value#valueview) | 216 (0xD8) | - | - | - |
| `m_flWeaponActionSpeedScale` | [value.View](/cs2/api_reference/engine/value#valueview) | 240 (0xF0) | - | - | - |
| `m_weaponCategory` | [value.View](/cs2/api_reference/engine/value#valueview) | 264 (0x0108) | - | - | - |
| `m_weaponType` | [value.View](/cs2/api_reference/engine/value#valueview) | 288 (0x0120) | - | - | - |
| `m_weaponExtraInfo` | [value.View](/cs2/api_reference/engine/value#valueview) | 312 (0x0138) | - | - | - |
| `m_flWeaponAmmo` | [value.View](/cs2/api_reference/engine/value#valueview) | 336 (0x0150) | - | - | - |
| `m_flWeaponAmmoMax` | [value.View](/cs2/api_reference/engine/value#valueview) | 360 (0x0168) | - | - | - |
| `m_flWeaponAmmoReserve` | [value.View](/cs2/api_reference/engine/value#valueview) | 384 (0x0180) | - | - | - |
| `m_bWeaponIsSilenced` | [value.View](/cs2/api_reference/engine/value#valueview) | 408 (0x0198) | - | - | - |
| `m_flWeaponIronsightAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 432 (0x01B0) | - | - | - |
| `m_bIsUsingLegacyModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 456 (0x01C8) | - | - | - |
| `m_idleVariation` | [value.View](/cs2/api_reference/engine/value#valueview) | 480 (0x01E0) | - | - | - |
| `m_deployVariation` | [value.View](/cs2/api_reference/engine/value#valueview) | 504 (0x01F8) | - | - | - |
| `m_attackType` | [value.View](/cs2/api_reference/engine/value#valueview) | 528 (0x0210) | - | - | - |
| `m_attackThrowStrength` | [value.View](/cs2/api_reference/engine/value#valueview) | 552 (0x0228) | - | - | - |
| `m_flAttackVariation` | [value.View](/cs2/api_reference/engine/value#valueview) | 576 (0x0240) | - | - | - |
| `m_inspectVariation` | [value.View](/cs2/api_reference/engine/value#valueview) | 600 (0x0258) | - | - | - |
| `m_inspectExtraInfo` | [value.View](/cs2/api_reference/engine/value#valueview) | 624 (0x0270) | - | - | - |
| `m_reloadStage` | [value.View](/cs2/api_reference/engine/value#valueview) | 648 (0x0288) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCS2PawnGraphController](/cs2/dumped_data/schema/server/CCS2PawnGraphController) | class | - |

