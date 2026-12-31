> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSWeaponMode"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CSWeaponMode

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Primary_Mode` | `0` | `0x00` | - |
| `Secondary_Mode` | `1` | `0x01` | - |
| `WeaponMode_MAX` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSWeaponBase](/cs2/dumped_data/schema/client/C_CSWeaponBase) | `m_weaponMode` | client | - |
| [CCSWeaponBase](/cs2/dumped_data/schema/server/CCSWeaponBase) | `m_weaponMode` | server | - |

