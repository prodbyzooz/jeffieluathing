> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingVignetteParameters_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingVignetteParameters\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `36 (0x24)`
- Size bytes: `36`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flVignetteStrength` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_vCenter` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 4 (0x04) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flRoundness` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flFeather` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_vColorTint` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PostProcessingResource\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingResource_t) | `m_vignetteParams` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingVignetteParameters\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingVignetteParameters_t) | class | differs |

