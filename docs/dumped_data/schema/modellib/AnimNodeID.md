> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimNodeID"
navbar: dynamic
asidebar: hide
---
# AnimNodeID

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_id` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimationGraphVisualizerPrimitiveBase](/cs2/dumped_data/schema/animgraphlib/CAnimationGraphVisualizerPrimitiveBase) | `m_OwningAnimNodePaths` | animgraphlib | - |
| [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | `m_path` | animgraphlib | - |
| [CMotionNode](/cs2/dumped_data/schema/animgraphlib/CMotionNode) | `m_id` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [AnimNodeID](/deadlock/dumped_data/schema/modellib/AnimNodeID) | class | differs |

