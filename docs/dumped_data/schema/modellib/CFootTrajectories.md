> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootTrajectories"
navbar: dynamic
asidebar: hide
---
# CFootTrajectories

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_trajectories` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFootTrajectory](/cs2/dumped_data/schema/modellib/CFootTrajectory)&gt; | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootStride](/cs2/dumped_data/schema/modellib/CFootStride) | `m_trajectories` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CFootTrajectories](/deadlock/dumped_data/schema/modellib/CFootTrajectories) | class | differs |

