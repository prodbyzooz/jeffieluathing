> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSWeaponCategory"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CSWeaponCategory

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WEAPONCATEGORY_OTHER` | `0` | `0x00` | - |
| `WEAPONCATEGORY_MELEE` | `1` | `0x01` | - |
| `WEAPONCATEGORY_SECONDARY` | `2` | `0x02` | - |
| `WEAPONCATEGORY_SMG` | `3` | `0x03` | - |
| `WEAPONCATEGORY_RIFLE` | `4` | `0x04` | - |
| `WEAPONCATEGORY_HEAVY` | `5` | `0x05` | - |
| `WEAPONCATEGORY_COUNT` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/client/CCSWeaponBaseVData) | `m_WeaponCategory` | client | - |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/server/CCSWeaponBaseVData) | `m_WeaponCategory` | server | - |

