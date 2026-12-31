> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityKeyValueData_t"
navbar: dynamic
asidebar: hide
---
# EntityKeyValueData\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_connections` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[EntityIOConnectionData\_t](/cs2/dumped_data/schema/worldrenderer/EntityIOConnectionData_t)&gt; | 8 (0x08) | - | - | - |
| `m_keyValuesData` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermEntityLumpData\_t](/cs2/dumped_data/schema/worldrenderer/PermEntityLumpData_t) | `m_entityKeyValues` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | worldrenderer | [EntityKeyValueData\_t](/deadlock/dumped_data/schema/worldrenderer/EntityKeyValueData_t) | class | differs |

