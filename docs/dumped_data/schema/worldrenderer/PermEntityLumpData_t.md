> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PermEntityLumpData_t"
navbar: dynamic
asidebar: hide
---
# PermEntityLumpData\_t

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
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_childLumps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 16 (0x10) | - | - | - |
| `m_entityKeyValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[EntityKeyValueData\_t](/cs2/dumped_data/schema/worldrenderer/EntityKeyValueData_t)&gt; | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | worldrenderer | [PermEntityLumpData\_t](/deadlock/dumped_data/schema/worldrenderer/PermEntityLumpData_t) | class | differs |

