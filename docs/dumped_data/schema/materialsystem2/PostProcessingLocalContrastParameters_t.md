> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PostProcessingLocalContrastParameters_t"
navbar: dynamic
asidebar: hide
---
# PostProcessingLocalContrastParameters\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flLocalContrastStrength` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flLocalContrastEdgeStrength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flLocalContrastVignetteStart` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flLocalContrastVignetteEnd` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flLocalContrastVignetteBlur` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PostProcessingResource\_t](/cs2/dumped_data/schema/materialsystem2/PostProcessingResource_t) | `m_localConstrastParams` | materialsystem2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [PostProcessingLocalContrastParameters\_t](/deadlock/dumped_data/schema/materialsystem2/PostProcessingLocalContrastParameters_t) | class | differs |

