> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SellbackPurchaseEntry_t"
navbar: dynamic
asidebar: hide
---
# SellbackPurchaseEntry\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_unDefIdx` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nCost` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nPrevArmor` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_bPrevHelmet` | [boolean](/cs2/api_reference/lua/base#boolean) | 60 (0x3C) | - | - | - |
| `m_hItem` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_BuyServices](/cs2/dumped_data/schema/server/CCSPlayer_BuyServices) | `m_vecSellbackPurchaseEntries` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [SellbackPurchaseEntry\_t](/cs2/dumped_data/schema/client/SellbackPurchaseEntry_t) | class | - |

