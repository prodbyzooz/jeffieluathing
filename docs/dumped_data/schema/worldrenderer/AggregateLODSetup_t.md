> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AggregateLODSetup_t"
navbar: dynamic
asidebar: hide
---
# AggregateLODSetup\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vLODOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_fMaxObjectScale` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_fSwitchDistances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AggregateSceneObject\_t](/cs2/dumped_data/schema/worldrenderer/AggregateSceneObject_t) | `m_lodSetups` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [AggregateLODSetup\_t](/deadlock/dumped_data/schema/scenesystem/AggregateLODSetup_t) | class | differs |

