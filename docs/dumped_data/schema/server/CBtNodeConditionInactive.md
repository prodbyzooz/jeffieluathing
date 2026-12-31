> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBtNodeConditionInactive"
navbar: dynamic
asidebar: hide
---
# CBtNodeConditionInactive

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `CBtNodeCondition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CBtNodeCondition](/cs2/dumped_data/schema/server/CBtNodeCondition) (class)
- [CBtNodeDecorator](/cs2/dumped_data/schema/server/CBtNodeDecorator) (class)
- [CBtNode](/cs2/dumped_data/schema/server/CBtNode) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flRoundStartThresholdSeconds` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_flSensorInactivityThresholdSeconds` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_SensorInactivityTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 128 (0x80) | - | - | - |

## Inherited Fields From CBtNode

No fields.

## Inherited Fields From CBtNodeDecorator

No fields.

## Inherited Fields From CBtNodeCondition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bNegated` | [boolean](/cs2/api_reference/lua/base#boolean) | 88 (0x58) | - | - | - |

