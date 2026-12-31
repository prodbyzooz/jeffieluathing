> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PermModelExtPart_t"
navbar: dynamic
asidebar: hide
---
# PermModelExtPart\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Transform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 0 (0x00) | - | - | - |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_nParent` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_refModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_ExtParts` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [PermModelExtPart\_t](/deadlock/dumped_data/schema/modellib/PermModelExtPart_t) | class | differs |

