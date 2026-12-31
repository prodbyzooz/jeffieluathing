> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCS2WeaponGraphController"
navbar: dynamic
asidebar: hide
---
# CCS2WeaponGraphController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1472 (0x05C0)`
- Size bytes: `1472`
- Parent: `CAnimGraphControllerBase`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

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

## Inherited Fields From CAnimGraphControllerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hExternalGraph` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCS2PawnGraphController](/cs2/dumped_data/schema/server/CCS2PawnGraphController) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCS2WeaponGraphController](/cs2/dumped_data/schema/client/CCS2WeaponGraphController) | class | - |

