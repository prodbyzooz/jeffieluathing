> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityIOTargetType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EntityIOTargetType\_t

Schema enum in module `entity2`.

## Summary

- Kind: `enum`
- Module: `entity2`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ENTITY_IO_TARGET_ENTITYNAME` | `2` | `0x02` | - |
| `ENTITY_IO_TARGET_EHANDLE` | `6` | `0x06` | - |
| `ENTITY_IO_TARGET_ENTITYNAME_OR_CLASSNAME` | `7` | `0x07` | - |
| `ENTITY_IO_TARGET_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EntityIOQueuePrioritizedEvent\_t](/cs2/dumped_data/schema/entity2/EntityIOQueuePrioritizedEvent_t) | `m_targetType` | entity2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | entity2 | [EntityIOTargetType\_t](/deadlock/dumped_data/schema/entity2/EntityIOTargetType_t) | enum | identical |

