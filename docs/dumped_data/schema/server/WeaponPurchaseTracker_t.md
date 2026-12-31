> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WeaponPurchaseTracker_t"
navbar: dynamic
asidebar: hide
---
# WeaponPurchaseTracker\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_weaponPurchases` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[WeaponPurchaseCount\_t](/cs2/dumped_data/schema/server/WeaponPurchaseCount_t)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayer_ActionTrackingServices) | `m_weaponPurchasesThisMatch` | server | - |
| [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayer_ActionTrackingServices) | `m_weaponPurchasesThisRound` | server | - |
| [CCSPlayer\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayer_ActionTrackingServices) | `m_weaponCarryOverIntoThisRound` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [WeaponPurchaseTracker\_t](/cs2/dumped_data/schema/client/WeaponPurchaseTracker_t) | class | - |

