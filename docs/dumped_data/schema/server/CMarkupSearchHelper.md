> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMarkupSearchHelper"
navbar: dynamic
asidebar: hide
---
# CMarkupSearchHelper

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `688 (0x02B0)`
- Size bytes: `688`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_navHull` | [NavHull\_t](/cs2/dumped_data/schema/navlib/NavHull_t) | 0 (0x00) | - | - | - |
| `m_tagString` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nameString` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_vRefPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `m_bRefPosSet` | [boolean](/cs2/api_reference/lua/base#boolean) | 36 (0x24) | - | - | - |
| `m_bUseStepHeight` | [boolean](/cs2/api_reference/lua/base#boolean) | 37 (0x25) | - | - | - |
| `m_bActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 38 (0x26) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMarkupSearch\_PathCostAreaFilter](/cs2/dumped_data/schema/server/CMarkupSearch_PathCostAreaFilter) | `m_searchHelper` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CMarkupSearchHelper](/deadlock/dumped_data/schema/server/CMarkupSearchHelper) | class | differs |

