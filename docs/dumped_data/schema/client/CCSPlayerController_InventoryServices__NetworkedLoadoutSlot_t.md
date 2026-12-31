> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_InventoryServices::NetworkedLoadoutSlot_t"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_InventoryServices::NetworkedLoadoutSlot\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `232 (0xE8)`
- Size bytes: `232`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `pItem` | [C\_EconItemView](/cs2/dumped_data/schema/client/C_EconItemView)? | 0 (0x00) | - | - | - |
| `team` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `slot` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/client/CCSPlayerController_InventoryServices) | `m_vecNetworkableLoadout` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayerController\_InventoryServices::NetworkedLoadoutSlot\_t](/cs2/dumped_data/schema/server/CCSPlayerController_InventoryServices::NetworkedLoadoutSlot_t) | class | - |

