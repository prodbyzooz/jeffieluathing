> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CIronSightController"
navbar: dynamic
asidebar: hide
---
# CIronSightController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIronSightAvailable` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_flIronSightAmount` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flIronSightAmountGained` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flIronSightAmountBiased` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSWeaponBase](/cs2/dumped_data/schema/server/CCSWeaponBase) | `m_IronSightController` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_IronSightController](/cs2/dumped_data/schema/client/C_IronSightController) | class | - |

