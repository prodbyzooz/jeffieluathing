> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MotionSelection"
navbar: dynamic
asidebar: hide
---
# MotionSelection

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_nConfigIndex` | [NetVarConfigIndex](/cs2/dumped_data/schema/animgraphlib/NetVarConfigIndex) | 36 (0x24) | - | - | - |
| `m_flCycleZeroTime` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_flPlaybackSpeed` | [value.View](/cs2/api_reference/engine/value#valueview) | 60 (0x3C) | - | - | - |
| `m_flStartTime` | [value.View](/cs2/api_reference/engine/value#valueview) | 72 (0x48) | - | - | - |
| `m_nSample` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MotionMatchingInstanceData](/cs2/dumped_data/schema/animgraphlib/MotionMatchingInstanceData) | `m_currentSelection` | animgraphlib | - |
| [MotionMatchingInstanceData](/cs2/dumped_data/schema/animgraphlib/MotionMatchingInstanceData) | `m_previousSelection` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [MotionSelection](/deadlock/dumped_data/schema/animgraphlib/MotionSelection) | class | differs |

