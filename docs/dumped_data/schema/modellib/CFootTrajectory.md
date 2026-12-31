> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootTrajectory"
navbar: dynamic
asidebar: hide
---
# CFootTrajectory

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_vOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | - |
| `m_flRotationOffset` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flProgression` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootTrajectories](/cs2/dumped_data/schema/modellib/CFootTrajectories) | `m_trajectories` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CFootTrajectory](/deadlock/dumped_data/schema/modellib/CFootTrajectory) | class | differs |

