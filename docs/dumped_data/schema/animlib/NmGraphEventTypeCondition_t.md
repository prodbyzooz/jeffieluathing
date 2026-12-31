> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmGraphEventTypeCondition_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmGraphEventTypeCondition\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Entry` | `0` | `0x00` | - |
| `FullyInState` | `1` | `0x01` | - |
| `Exit` | `2` | `0x02` | - |
| `Timed` | `3` | `0x03` | - |
| `Generic` | `4` | `0x04` | - |
| `Any` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmGraphEventConditionNode.Condition\_t](/cs2/dumped_data/schema/animlib/CNmGraphEventConditionNode::Condition_t) | `m_eventTypeCondition` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmGraphEventTypeCondition\_t](/deadlock/dumped_data/schema/animlib/NmGraphEventTypeCondition_t) | enum | identical |

