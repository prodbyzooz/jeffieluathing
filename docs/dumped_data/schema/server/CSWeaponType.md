> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSWeaponType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CSWeaponType

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 12

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WEAPONTYPE_KNIFE` | `0` | `0x00` | - |
| `WEAPONTYPE_PISTOL` | `1` | `0x01` | - |
| `WEAPONTYPE_SUBMACHINEGUN` | `2` | `0x02` | - |
| `WEAPONTYPE_RIFLE` | `3` | `0x03` | - |
| `WEAPONTYPE_SHOTGUN` | `4` | `0x04` | - |
| `WEAPONTYPE_SNIPER_RIFLE` | `5` | `0x05` | - |
| `WEAPONTYPE_MACHINEGUN` | `6` | `0x06` | - |
| `WEAPONTYPE_C4` | `7` | `0x07` | - |
| `WEAPONTYPE_TASER` | `8` | `0x08` | - |
| `WEAPONTYPE_GRENADE` | `9` | `0x09` | - |
| `WEAPONTYPE_EQUIPMENT` | `10` | `0x0A` | - |
| `WEAPONTYPE_STACKABLEITEM` | `11` | `0x0B` | - |
| `WEAPONTYPE_UNKNOWN` | `12` | `0x0C` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/client/CCSWeaponBaseVData) | `m_WeaponType` | client | - |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/server/CCSWeaponBaseVData) | `m_WeaponType` | server | - |

