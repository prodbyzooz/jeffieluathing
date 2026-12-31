> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "hudtextparms_t"
navbar: dynamic
asidebar: hide
---
# hudtextparms\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `color1` | [Color](/cs2/api_reference/mathlib/color#color-1) | 0 (0x00) | - | - | - |
| `color2` | [Color](/cs2/api_reference/mathlib/color#color-1) | 4 (0x04) | - | - | - |
| `effect` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `channel` | [number](/cs2/api_reference/lua/base#number) | 9 (0x09) | - | - | - |
| `x` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `y` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameText](/cs2/dumped_data/schema/server/CGameText) | `m_textParms` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [hudtextparms\_t](/deadlock/dumped_data/schema/server/hudtextparms_t) | class | differs |

