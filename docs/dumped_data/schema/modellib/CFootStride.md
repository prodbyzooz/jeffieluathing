> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootStride"
navbar: dynamic
asidebar: hide
---
# CFootStride

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_definition` | [CFootCycleDefinition](/cs2/dumped_data/schema/modellib/CFootCycleDefinition) | 0 (0x00) | - | - | - |
| `m_trajectories` | [CFootTrajectories](/cs2/dumped_data/schema/modellib/CFootTrajectories) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootMotion](/cs2/dumped_data/schema/modellib/CFootMotion) | `m_strides` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CFootStride](/deadlock/dumped_data/schema/modellib/CFootStride) | class | differs |

