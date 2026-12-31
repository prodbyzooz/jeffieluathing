> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WeaponPurchaseTracker_t"
navbar: dynamic
asidebar: hide
---
# WeaponPurchaseTracker\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_weaponPurchases` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[WeaponPurchaseCount\_t](/cs2/dumped_data/schema/client/WeaponPurchaseCount_t)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayer_ActionTrackingServices) | `m_weaponPurchasesThisMatch` | client | - |
| [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayer_ActionTrackingServices) | `m_weaponPurchasesThisRound` | client | - |
| [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayer_ActionTrackingServices) | `m_weaponCarryOverIntoThisRound` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/server/WeaponPurchaseTracker_t) | class | - |

