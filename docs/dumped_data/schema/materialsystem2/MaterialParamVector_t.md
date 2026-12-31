> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialParamVector_t"
navbar: dynamic
asidebar: hide
---
# MaterialParamVector\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `MaterialParam_t`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [MaterialParam\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParam_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_value` | [Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d) | 8 (0x08) | - | - | - |

## Inherited Fields From MaterialParam\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MaterialResourceData\_t](/cs2/dumped_data/schema/materialsystem2/MaterialResourceData_t) | `m_vectorParams` | materialsystem2 | - |
| [MaterialResourceData\_t](/cs2/dumped_data/schema/materialsystem2/MaterialResourceData_t) | `m_vectorAttributes` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [MaterialParamVector\_t](/deadlock/dumped_data/schema/materialsystem2/MaterialParamVector_t) | class | differs |

