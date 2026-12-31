> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ActiveModelConfig_t"
navbar: dynamic
asidebar: hide
---
# ActiveModelConfig\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Handle` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `m_AssociatedEntities` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity)&gt; | 64 (0x40) | - | - | - |
| `m_AssociatedEntityNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 88 (0x58) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [ActiveModelConfig\_t](/cs2/dumped_data/schema/server/ActiveModelConfig_t) | class | - |
| Deadlock | client | [ActiveModelConfig\_t](/deadlock/dumped_data/schema/client/ActiveModelConfig_t) | class | differs |

