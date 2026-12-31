> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotorController"
navbar: dynamic
asidebar: hide
---
# CMotorController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_speed` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_maxTorque` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_axis` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_inertiaFactor` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysMotor](/cs2/dumped_data/schema/server/CPhysMotor) | `m_motor` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CMotorController](/deadlock/dumped_data/schema/server/CMotorController) | class | differs |

