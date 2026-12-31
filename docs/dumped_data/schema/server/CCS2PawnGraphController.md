> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCS2PawnGraphController"
navbar: dynamic
asidebar: hide
---
# CCS2PawnGraphController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `2144 (0x0860)`
- Size bytes: `2144`
- Parent: `CCS2WeaponGraphController`
- Inherited fields: `21`
- Product: Counter-Strike 2

## Inheritance

- [CCS2WeaponGraphController](/cs2/dumped_data/schema/server/CCS2WeaponGraphController) (class)
- [CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsDefusing` | [value.View](/cs2/api_reference/engine/value#valueview) | 1472 (0x05C0) | - | - | - |
| `m_moveType` | [value.View](/cs2/api_reference/engine/value#valueview) | 1496 (0x05D8) | - | - | - |
| `m_moveDirectionID` | [value.View](/cs2/api_reference/engine/value#valueview) | 1520 (0x05F0) | - | - | - |
| `m_flMoveSpeedX` | [value.View](/cs2/api_reference/engine/value#valueview) | 1544 (0x0608) | - | - | - |
| `m_flMoveSpeedY` | [value.View](/cs2/api_reference/engine/value#valueview) | 1568 (0x0620) | - | - | - |
| `m_flMoveSpeedHorizontal` | [value.View](/cs2/api_reference/engine/value#valueview) | 1592 (0x0638) | - | - | - |
| `m_flPreviousMoveSpeedHorizontal` | [value.View](/cs2/api_reference/engine/value#valueview) | 1616 (0x0650) | - | - | - |
| `m_flCrouchAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 1640 (0x0668) | - | - | - |
| `m_bIsWalking` | [value.View](/cs2/api_reference/engine/value#valueview) | 1664 (0x0680) | - | - | - |
| `m_flWeaponDropAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 1688 (0x0698) | - | - | - |
| `m_groundAction` | [value.View](/cs2/api_reference/engine/value#valueview) | 1712 (0x06B0) | - | - | - |
| `m_groundActionDirectionID` | [value.View](/cs2/api_reference/engine/value#valueview) | 1736 (0x06C8) | - | - | - |
| `m_flGroundTurnAngleOrVelocity` | [value.View](/cs2/api_reference/engine/value#valueview) | 1760 (0x06E0) | - | - | - |
| `m_flLadderCycle` | [value.View](/cs2/api_reference/engine/value#valueview) | 1784 (0x06F8) | - | - | - |
| `m_flLadderYaw` | [value.View](/cs2/api_reference/engine/value#valueview) | 1808 (0x0710) | - | - | - |
| `m_flLadderYawBackwards` | [value.View](/cs2/api_reference/engine/value#valueview) | 1832 (0x0728) | - | - | - |
| `m_airAction` | [value.View](/cs2/api_reference/engine/value#valueview) | 1856 (0x0740) | - | - | - |
| `m_flAirHeightAboveGround` | [value.View](/cs2/api_reference/engine/value#valueview) | 1880 (0x0758) | - | - | - |
| `m_leftFootTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 1904 (0x0770) | - | - | - |
| `m_rightFootTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 1928 (0x0788) | - | - | - |
| `m_flFlashedAmount` | [value.View](/cs2/api_reference/engine/value#valueview) | 1952 (0x07A0) | - | - | - |
| `m_flAimPitchAngle` | [value.View](/cs2/api_reference/engine/value#valueview) | 1976 (0x07B8) | - | - | - |
| `m_flAimYawAngle` | [value.View](/cs2/api_reference/engine/value#valueview) | 2000 (0x07D0) | - | - | - |
| `m_flinchHead` | [value.View](/cs2/api_reference/engine/value#valueview) | 2024 (0x07E8) | - | - | - |
| `m_flinchHeadRestart` | [value.View](/cs2/api_reference/engine/value#valueview) | 2048 (0x0800) | - | - | - |
| `m_flinchBody` | [value.View](/cs2/api_reference/engine/value#valueview) | 2072 (0x0818) | - | - | - |
| `m_flinchBodyRestart` | [value.View](/cs2/api_reference/engine/value#valueview) | 2096 (0x0830) | - | - | - |
| `m_flinchIsOnFire` | [value.View](/cs2/api_reference/engine/value#valueview) | 2120 (0x0848) | - | - | - |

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
| - | client | [CCS2PawnGraphController](/cs2/dumped_data/schema/client/CCS2PawnGraphController) | class | - |

