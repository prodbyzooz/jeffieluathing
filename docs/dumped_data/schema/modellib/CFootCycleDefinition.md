> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootCycleDefinition"
navbar: dynamic
asidebar: hide
---
# CFootCycleDefinition

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `60 (0x3C)`
- Size bytes: `60`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vStancePositionMS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_vMidpointPositionMS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_flStanceDirectionMS` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_vToStrideStartPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 28 (0x1C) | - | - | - |
| `m_stanceCycle` | [CAnimCycle](/cs2/dumped_data/schema/modellib/CAnimCycle) | 40 (0x28) | - | - | - |
| `m_footLiftCycle` | [CFootCycle](/cs2/dumped_data/schema/modellib/CFootCycle) | 44 (0x2C) | - | - | - |
| `m_footOffCycle` | [CFootCycle](/cs2/dumped_data/schema/modellib/CFootCycle) | 48 (0x30) | - | - | - |
| `m_footStrikeCycle` | [CFootCycle](/cs2/dumped_data/schema/modellib/CFootCycle) | 52 (0x34) | - | - | - |
| `m_footLandCycle` | [CFootCycle](/cs2/dumped_data/schema/modellib/CFootCycle) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootStride](/cs2/dumped_data/schema/modellib/CFootStride) | `m_definition` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CFootCycleDefinition](/deadlock/dumped_data/schema/modellib/CFootCycleDefinition) | class | differs |

