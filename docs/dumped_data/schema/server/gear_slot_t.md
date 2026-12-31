> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "gear_slot_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# gear\_slot\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 13

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `GEAR_SLOT_RIFLE` | `0` | `0x00` | - |
| `GEAR_SLOT_FIRST` | `0` | `0x00` | - |
| `GEAR_SLOT_PISTOL` | `1` | `0x01` | - |
| `GEAR_SLOT_KNIFE` | `2` | `0x02` | - |
| `GEAR_SLOT_GRENADES` | `3` | `0x03` | - |
| `GEAR_SLOT_C4` | `4` | `0x04` | - |
| `GEAR_SLOT_RESERVED_SLOT6` | `5` | `0x05` | - |
| `GEAR_SLOT_RESERVED_SLOT7` | `6` | `0x06` | - |
| `GEAR_SLOT_RESERVED_SLOT8` | `7` | `0x07` | - |
| `GEAR_SLOT_RESERVED_SLOT9` | `8` | `0x08` | - |
| `GEAR_SLOT_RESERVED_SLOT10` | `9` | `0x09` | - |
| `GEAR_SLOT_RESERVED_SLOT11` | `10` | `0x0A` | - |
| `GEAR_SLOT_BOOSTS` | `11` | `0x0B` | - |
| `GEAR_SLOT_UTILITY` | `12` | `0x0C` | - |
| `GEAR_SLOT_LAST` | `12` | `0x0C` | - |
| `GEAR_SLOT_COUNT` | `13` | `0x0D` | - |
| `GEAR_SLOT_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/client/CCSWeaponBaseVData) | `m_GearSlot` | client | - |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/server/CCSWeaponBaseVData) | `m_GearSlot` | server | - |

