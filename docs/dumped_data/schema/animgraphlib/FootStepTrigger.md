> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FootStepTrigger"
navbar: dynamic
asidebar: hide
---
# FootStepTrigger

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 0 (0x00) | - | - | - |
| `m_nFootIndex` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_triggerPhase` | [StepPhase](/cs2/dumped_data/schema/animgraphlib/StepPhase) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootStepTriggerUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootStepTriggerUpdateNode) | `m_triggers` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FootStepTrigger](/deadlock/dumped_data/schema/animgraphlib/FootStepTrigger) | class | differs |

