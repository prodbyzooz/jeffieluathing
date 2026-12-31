> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityIOConnectionData_t"
navbar: dynamic
asidebar: hide
---
# EntityIOConnectionData\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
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
| `m_outputName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_targetType` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_targetName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_inputName` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_overrideParam` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_flDelay` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nTimesToFire` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_paramMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EntityKeyValueData\_t](/cs2/dumped_data/schema/worldrenderer/EntityKeyValueData_t) | `m_connections` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | worldrenderer | [EntityIOConnectionData\_t](/deadlock/dumped_data/schema/worldrenderer/EntityIOConnectionData_t) | class | differs |

