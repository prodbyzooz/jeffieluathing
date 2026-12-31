> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMovementStatsProperty"
navbar: dynamic
asidebar: hide
---
# CMovementStatsProperty

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nUseCounter` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_emaMovementDirection` | [CVectorExponentialMovingAverage](/cs2/dumped_data/schema/server/CVectorExponentialMovingAverage) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseCombatCharacter](/cs2/dumped_data/schema/server/CBaseCombatCharacter) | `m_movementStats` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CMovementStatsProperty](/deadlock/dumped_data/schema/server/CMovementStatsProperty) | class | differs |

