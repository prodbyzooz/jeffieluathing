> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WeaponPurchaseCount_t"
navbar: dynamic
asidebar: hide
---
# WeaponPurchaseCount\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nItemDefIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nCount` | [number](/cs2/api_reference/lua/base#number) | 50 (0x32) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/client/WeaponPurchaseTracker_t) | `m_weaponPurchases` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [WeaponPurchaseCount\_t](/cs2/dumped_data/schema/server/WeaponPurchaseCount_t) | class | - |

