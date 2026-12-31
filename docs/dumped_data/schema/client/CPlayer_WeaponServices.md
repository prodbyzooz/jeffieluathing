> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_WeaponServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_WeaponServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `168 (0xA8)`
- Size bytes: `168`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hMyWeapons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BasePlayerWeapon](/cs2/dumped_data/schema/client/C_BasePlayerWeapon)&gt; | 72 (0x48) | - | - | - |
| `m_hActiveWeapon` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 96 (0x60) | - | - | - |
| `m_hLastWeapon` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 100 (0x64) | - | - | - |
| `m_iAmmo` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 104 (0x68) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BasePlayerPawn](/cs2/dumped_data/schema/client/C_BasePlayerPawn) | `m_pWeaponServices` | client | - |
| [CCSPlayer\_WeaponServices](/cs2/dumped_data/schema/client/CCSPlayer_WeaponServices) | - | client | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CPlayer\_WeaponServices](/cs2/dumped_data/schema/server/CPlayer_WeaponServices) | class | - |
| Deadlock | client | [CPlayer\_WeaponServices](/deadlock/dumped_data/schema/client/CPlayer_WeaponServices) | class | differs |

