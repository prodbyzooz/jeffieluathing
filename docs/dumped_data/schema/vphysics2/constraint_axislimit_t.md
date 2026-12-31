> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "constraint_axislimit_t"
navbar: dynamic
asidebar: hide
---
# constraint\_axislimit\_t

Schema class in module `vphysics2`.

## Summary

- Kind: `class`
- Module: `vphysics2`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `flMinRotation` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `flMaxRotation` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `flMotorTargetAngSpeed` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `flMotorMaxTorque` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [constraint\_hingeparams\_t](/cs2/dumped_data/schema/vphysics2/constraint_hingeparams_t) | `hingeAxis` | vphysics2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | vphysics2 | [constraint\_axislimit\_t](/deadlock/dumped_data/schema/vphysics2/constraint_axislimit_t) | class | differs |

