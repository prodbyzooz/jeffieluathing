> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AggregateInstanceStreamOnDiskData_t"
navbar: dynamic
asidebar: hide
---
# AggregateInstanceStreamOnDiskData\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_DecodedSize` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_BufferData` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_aggregateInstanceStreams` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [AggregateInstanceStreamOnDiskData\_t](/deadlock/dumped_data/schema/scenesystem/AggregateInstanceStreamOnDiskData_t) | class | differs |

