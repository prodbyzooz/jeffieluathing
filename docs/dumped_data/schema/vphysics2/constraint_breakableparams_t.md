> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "constraint_breakableparams_t"
navbar: dynamic
asidebar: hide
---
# constraint\_breakableparams\_t

Schema class in module `vphysics2`.

## Summary

- Kind: `class`
- Module: `vphysics2`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `strength` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `forceLimit` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `torqueLimit` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `bodyMassScale` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 12 (0x0C) | - | - | - |
| `isActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [constraint\_hingeparams\_t](/cs2/dumped_data/schema/vphysics2/constraint_hingeparams_t) | `constraint` | vphysics2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [constraint\_breakableparams\_t](/deadlock/dumped_data/schema/vphysics2/constraint_breakableparams_t) | class | differs |

