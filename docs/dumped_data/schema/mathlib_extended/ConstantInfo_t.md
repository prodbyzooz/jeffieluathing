> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ConstantInfo_t"
navbar: dynamic
asidebar: hide
---
# ConstantInfo\_t

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nameToken` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 8 (0x08) | - | - | - |
| `m_flValue` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuseSymbolTable](/cs2/dumped_data/schema/mathlib_extended/CFuseSymbolTable) | `m_constants` | mathlib\_extended | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [ConstantInfo\_t](/deadlock/dumped_data/schema/mathlib_extended/ConstantInfo_t) | class | differs |

