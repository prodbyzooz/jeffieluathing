> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnNode_t"
navbar: dynamic
asidebar: hide
---
# RnNode\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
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
| `m_vMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_nChildren` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_vMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_nTriangleOffset` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnMesh\_t](/cs2/dumped_data/schema/physicslib/RnMesh_t) | `m_Nodes` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnNode\_t](/deadlock/dumped_data/schema/physicslib/RnNode_t) | class | differs |

