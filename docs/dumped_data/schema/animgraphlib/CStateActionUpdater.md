> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStateActionUpdater"
navbar: dynamic
asidebar: hide
---
# CStateActionUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pAction` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_eBehavior` | [StateActionBehavior](/cs2/dumped_data/schema/animgraphlib/StateActionBehavior) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CStateUpdateData](/cs2/dumped_data/schema/animgraphlib/CStateUpdateData) | `m_actions` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CStateActionUpdater](/deadlock/dumped_data/schema/animgraphlib/CStateActionUpdater) | class | differs |

