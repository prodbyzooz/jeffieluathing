> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialParamFloat_t"
navbar: dynamic
asidebar: hide
---
# MaterialParamFloat\_t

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
| `m_flValue` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From MaterialParam\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MaterialResourceData\_t](/cs2/dumped_data/schema/materialsystem2/MaterialResourceData_t) | `m_floatParams` | materialsystem2 | - |
| [MaterialResourceData\_t](/cs2/dumped_data/schema/materialsystem2/MaterialResourceData_t) | `m_floatAttributes` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [MaterialParamFloat\_t](/deadlock/dumped_data/schema/materialsystem2/MaterialParamFloat_t) | class | differs |

