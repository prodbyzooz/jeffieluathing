> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_WeaponServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_WeaponServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `5640 (0x1608)`
- Size bytes: `5640`
- Parent: `CPlayer_WeaponServices`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_WeaponServices](/cs2/dumped_data/schema/client/CPlayer_WeaponServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flNextAttack` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |
| `m_nOldTotalShootPositionHistoryCount` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_nOldTotalInputHistoryCount` | [number](/cs2/api_reference/lua/base#number) | 880 (0x0370) | - | - | - |
| `m_networkAnimTiming` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 5568 (0x15C0) | - | - | - |
| `m_bBlockInspectUntilNextGraphUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 5592 (0x15D8) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_WeaponServices

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hMyWeapons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BasePlayerWeapon](/cs2/dumped_data/schema/client/C_BasePlayerWeapon)&gt; | 72 (0x48) | - | - | - |
| `m_hActiveWeapon` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 96 (0x60) | - | - | - |
| `m_hLastWeapon` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 100 (0x64) | - | - | - |
| `m_iAmmo` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pWeaponServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_WeaponServices](/cs2/dumped_data/schema/server/CCSPlayer_WeaponServices) | class | - |

