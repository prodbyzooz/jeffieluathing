> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "entitytable_t"
navbar: dynamic
asidebar: hide
---
# entitytable\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `id` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `edictindex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 4 (0x04) | - | - | - |
| `saveentityindex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 8 (0x08) | - | - | - |
| `bWasSaved` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |
| `flags` | [SaveRestoreTableFlags\_t](/cs2/dumped_data/schema/server/SaveRestoreTableFlags_t) | 24 (0x18) | - | - | - |
| `classname` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `globalname` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `entityname` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `landmarkModelSpace` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 56 (0x38) | - | - | - |
| `m_pPrecacheEntityKeys` | [CEntityKeyValues](/cs2/dumped_data/schema/entity2/CEntityKeyValues)? | 72 (0x48) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [entitytable\_t](/deadlock/dumped_data/schema/server/entitytable_t) | class | differs |

