> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRootMotion"
navbar: dynamic
asidebar: hide
---
# CRootMotion

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_deltaTransform` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_vVelocityMS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_vUpOverride` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PerTickSettings\_t](/cs2/dumped_data/schema/animgraphlib/PerTickSettings_t) | `m_rootMotion` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CRootMotion](/deadlock/dumped_data/schema/animgraphlib/CRootMotion) | class | differs |

