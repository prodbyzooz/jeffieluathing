> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ItemFlagTypes_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ItemFlagTypes\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 128

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ITEM_FLAG_NONE` | `0` | `0x00` | - |
| `ITEM_FLAG_CAN_SELECT_WITHOUT_AMMO` | `1` | `0x01` | - |
| `ITEM_FLAG_NOAUTORELOAD` | `2` | `0x02` | - |
| `ITEM_FLAG_NOAUTOSWITCHEMPTY` | `4` | `0x04` | - |
| `ITEM_FLAG_LIMITINWORLD` | `8` | `0x08` | - |
| `ITEM_FLAG_EXHAUSTIBLE` | `16` | `0x10` | - |
| `ITEM_FLAG_DOHITLOCATIONDMG` | `32` | `0x20` | - |
| `ITEM_FLAG_NOAMMOPICKUPS` | `64` | `0x40` | - |
| `ITEM_FLAG_NOITEMPICKUP` | `128` | `0x80` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerWeaponVData](/cs2/dumped_data/schema/client/CBasePlayerWeaponVData) | `m_iFlags` | client | - |
| [CBasePlayerWeaponVData](/cs2/dumped_data/schema/server/CBasePlayerWeaponVData) | `m_iFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ItemFlagTypes\_t](/deadlock/dumped_data/schema/server/ItemFlagTypes_t) | enum | identical |

