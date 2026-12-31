> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuseSymbolTable"
navbar: dynamic
asidebar: hide
---
# CFuseSymbolTable

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_constants` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ConstantInfo\_t](/cs2/dumped_data/schema/mathlib_extended/ConstantInfo_t)&gt; | 0 (0x00) | - | - | - |
| `m_variables` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VariableInfo\_t](/cs2/dumped_data/schema/mathlib_extended/VariableInfo_t)&gt; | 24 (0x18) | - | - | - |
| `m_functions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FunctionInfo\_t](/cs2/dumped_data/schema/mathlib_extended/FunctionInfo_t)&gt; | 48 (0x30) | - | - | - |
| `m_constantMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 72 (0x48) | - | - | - |
| `m_variableMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 104 (0x68) | - | - | - |
| `m_functionMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 136 (0x88) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [CFuseSymbolTable](/deadlock/dumped_data/schema/mathlib_extended/CFuseSymbolTable) | class | differs |

