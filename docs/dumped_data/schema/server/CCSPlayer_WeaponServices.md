> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_WeaponServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_WeaponServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `6328 (0x18B8)`
- Size bytes: `6328`
- Parent: `CPlayer_WeaponServices`
- Inherited fields: `7`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_WeaponServices](/cs2/dumped_data/schema/server/CPlayer_WeaponServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flNextAttack` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_hSavedWeapon` | [value.View](/cs2/api_reference/engine/value#valueview) | 196 (0xC4) | - | - | - |
| `m_nTimeToMelee` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_nTimeToSecondary` | [number](/cs2/api_reference/lua/base#number) | 204 (0xCC) | - | - | - |
| `m_nTimeToPrimary` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |
| `m_nTimeToSniperRifle` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_bIsBeingGivenItem` | [boolean](/cs2/api_reference/lua/base#boolean) | 216 (0xD8) | - | - | - |
| `m_bIsPickingUpItemWithUse` | [boolean](/cs2/api_reference/lua/base#boolean) | 217 (0xD9) | - | - | - |
| `m_bPickedUpWeapon` | [boolean](/cs2/api_reference/lua/base#boolean) | 218 (0xDA) | - | - | - |
| `m_bDisableAutoDeploy` | [boolean](/cs2/api_reference/lua/base#boolean) | 219 (0xDB) | - | - | - |
| `m_bIsPickingUpGroundWeapon` | [boolean](/cs2/api_reference/lua/base#boolean) | 220 (0xDC) | - | - | - |
| `m_networkAnimTiming` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 6296 (0x1898) | - | - | - |
| `m_bBlockInspectUntilNextGraphUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 6320 (0x18B0) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_WeaponServices

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hMyWeapons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 72 (0x48) | - | - | - |
| `m_hActiveWeapon` | [value.View](/cs2/api_reference/engine/value#valueview) | 96 (0x60) | - | - | - |
| `m_hLastWeapon` | [value.View](/cs2/api_reference/engine/value#valueview) | 100 (0x64) | - | - | - |
| `m_iAmmo` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 104 (0x68) | - | - | - |
| `m_bPreventWeaponPickup` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_WeaponServices](/cs2/dumped_data/schema/client/CCSPlayer_WeaponServices) | class | - |

