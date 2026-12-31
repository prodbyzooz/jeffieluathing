> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEconItemAttribute"
navbar: dynamic
asidebar: hide
---
# CEconItemAttribute

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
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
| `m_iAttributeDefinitionIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flValue` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flInitialValue` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nRefundableCurrency` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_bSetBonus` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAttributeList](/cs2/dumped_data/schema/client/CAttributeList) | `m_Attributes` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CEconItemAttribute](/cs2/dumped_data/schema/server/CEconItemAttribute) | class | - |
| Deadlock | client | [C\_EconItemAttribute](/deadlock/dumped_data/schema/client/C_EconItemAttribute) | class | differs |

