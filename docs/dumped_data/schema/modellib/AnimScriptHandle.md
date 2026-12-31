> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimScriptHandle"
navbar: dynamic
asidebar: hide
---
# AnimScriptHandle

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
| [CAnimScriptComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimScriptComponentUpdater) | `m_hScript` | animgraphlib | - |
| [CExpressionActionUpdater](/cs2/dumped_data/schema/animgraphlib/CExpressionActionUpdater) | `m_hScript` | animgraphlib | - |
| [CMotionGraphGroup](/cs2/dumped_data/schema/animgraphlib/CMotionGraphGroup) | `m_hIsActiveScript` | animgraphlib | - |
| [CStateUpdateData](/cs2/dumped_data/schema/animgraphlib/CStateUpdateData) | `m_hScript` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [AnimScriptHandle](/deadlock/dumped_data/schema/modellib/AnimScriptHandle) | class | differs |

