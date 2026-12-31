> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FunctionInfo_t"
navbar: dynamic
asidebar: hide
---
# FunctionInfo\_t

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nameToken` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 16 (0x10) | - | - | - |
| `m_nParamCount` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nIndex` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_bIsPure` | [boolean](/cs2/api_reference/lua/base#boolean) | 26 (0x1A) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuseSymbolTable](/cs2/dumped_data/schema/mathlib_extended/CFuseSymbolTable) | `m_functions` | mathlib\_extended | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [FunctionInfo\_t](/deadlock/dumped_data/schema/mathlib_extended/FunctionInfo_t) | class | differs |

