> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointDefinitionWithTimeValues_t"
navbar: dynamic
asidebar: hide
---
# PointDefinitionWithTimeValues\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `PointDefinition_t`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [PointDefinition\_t](/cs2/dumped_data/schema/particles/PointDefinition_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flTimeDuration` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Duration value for path point" |

## Inherited Fields From PointDefinition\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Control point" |
| `m_bLocalCoords` | [boolean](/cs2/api_reference/lua/base#boolean) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Use local coordinates for offset" |
| `m_vOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Offset from control point" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_ConstrainDistanceToUserSpecifiedPath](/cs2/dumped_data/schema/particles/C_OP_ConstrainDistanceToUserSpecifiedPath) | `m_pointList` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [PointDefinitionWithTimeValues\_t](/deadlock/dumped_data/schema/particles/PointDefinitionWithTimeValues_t) | class | differs |

