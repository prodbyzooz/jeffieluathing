> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CHintMessage"
navbar: dynamic
asidebar: hide
---
# CHintMessage

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hintString` | [string](/cs2/api_reference/lua/base#string)? | 0 (0x00) | - | - | - |
| `m_args` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 8 (0x08) | - | - | - |
| `m_duration` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CHintMessageQueue](/cs2/dumped_data/schema/server/CHintMessageQueue) | `m_messages` | server | - |

