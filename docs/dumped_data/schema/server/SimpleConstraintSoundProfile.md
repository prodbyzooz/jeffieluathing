> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SimpleConstraintSoundProfile"
navbar: dynamic
asidebar: hide
---
# SimpleConstraintSoundProfile

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_flKeyPointMinSoundThreshold` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flKeyPointMaxSoundThreshold` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_reversalSoundThresholdSmall` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_reversalSoundThresholdMedium` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_reversalSoundThresholdLarge` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ConstraintSoundInfo](/cs2/dumped_data/schema/server/ConstraintSoundInfo) | `m_soundProfile` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SimpleConstraintSoundProfile](/deadlock/dumped_data/schema/server/SimpleConstraintSoundProfile) | class | differs |

