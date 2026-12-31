> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PermModelInfo_t"
navbar: dynamic
asidebar: hide
---
# PermModelInfo\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_vHullMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 4 (0x04) | - | - | - |
| `m_vHullMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_vViewMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 28 (0x1C) | - | - | - |
| `m_vViewMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_flMass` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_vEyePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 56 (0x38) | - | - | - |
| `m_flMaxEyeDeflection` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_sSurfaceProperty` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |
| `m_keyValueText` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_modelInfo` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [PermModelInfo\_t](/deadlock/dumped_data/schema/modellib/PermModelInfo_t) | class | differs |

