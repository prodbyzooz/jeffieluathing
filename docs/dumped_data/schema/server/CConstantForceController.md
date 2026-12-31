> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CConstantForceController"
navbar: dynamic
asidebar: hide
---
# CConstantForceController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_linear` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_angular` | [RotationVector](/cs2/api_reference/mathlib/euler#rotationvector) | 24 (0x18) | - | - | - |
| `m_linearSave` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |
| `m_angularSave` | [RotationVector](/cs2/api_reference/mathlib/euler#rotationvector) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysForce](/cs2/dumped_data/schema/server/CPhysForce) | `m_integrator` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CConstantForceController](/deadlock/dumped_data/schema/server/CConstantForceController) | class | differs |

