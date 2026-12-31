> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialParamString_t"
navbar: dynamic
asidebar: hide
---
# MaterialParamString\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `MaterialParam_t`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [MaterialParam\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParam_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_value` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |

## Inherited Fields From MaterialParam\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MaterialResourceData\_t](/cs2/dumped_data/schema/materialsystem2/MaterialResourceData_t) | `m_stringAttributes` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [MaterialParamString\_t](/deadlock/dumped_data/schema/materialsystem2/MaterialParamString_t) | class | differs |

