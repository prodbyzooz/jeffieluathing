> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VariableInfo_t"
navbar: dynamic
asidebar: hide
---
# VariableInfo\_t

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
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
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nameToken` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 8 (0x08) | - | - | - |
| `m_nIndex` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_nNumComponents` | [number](/cs2/api_reference/lua/base#number) | 14 (0x0E) | - | - | - |
| `m_eVarType` | [FuseVariableType\_t](/cs2/dumped_data/schema/mathlib_extended/FuseVariableType_t) | 15 (0x0F) | - | - | - |
| `m_eAccess` | [FuseVariableAccess\_t](/cs2/dumped_data/schema/mathlib_extended/FuseVariableAccess_t) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuseSymbolTable](/cs2/dumped_data/schema/mathlib_extended/CFuseSymbolTable) | `m_variables` | mathlib\_extended | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [VariableInfo\_t](/deadlock/dumped_data/schema/mathlib_extended/VariableInfo_t) | class | differs |

