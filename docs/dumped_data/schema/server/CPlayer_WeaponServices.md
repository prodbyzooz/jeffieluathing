> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayer_WeaponServices"
navbar: dynamic
asidebar: hide
---
# CPlayer\_WeaponServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hMyWeapons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 72 (0x48) | - | - | - |
| `m_hActiveWeapon` | [value.View](/cs2/api_reference/engine/value#valueview) | 96 (0x60) | - | - | - |
| `m_hLastWeapon` | [value.View](/cs2/api_reference/engine/value#valueview) | 100 (0x64) | - | - | - |
| `m_iAmmo` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 104 (0x68) | - | - | - |
| `m_bPreventWeaponPickup` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_pWeaponServices` | server | - |
| [CCSPlayer\_WeaponServices](/cs2/dumped_data/schema/server/CCSPlayer_WeaponServices) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPlayer\_WeaponServices](/cs2/dumped_data/schema/client/CPlayer_WeaponServices) | class | - |
| Deadlock | server | [CPlayer\_WeaponServices](/deadlock/dumped_data/schema/server/CPlayer_WeaponServices) | class | differs |

