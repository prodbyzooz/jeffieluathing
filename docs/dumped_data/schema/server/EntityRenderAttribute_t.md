> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityRenderAttribute_t"
navbar: dynamic
asidebar: hide
---
# EntityRenderAttribute\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ID` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 48 (0x30) | - | - | - |
| `m_Values` | [Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d) | 52 (0x34) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_vecRenderAttributes` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [EntityRenderAttribute\_t](/cs2/dumped_data/schema/client/EntityRenderAttribute_t) | class | - |
| Deadlock | server | [EntityRenderAttribute\_t](/deadlock/dumped_data/schema/server/EntityRenderAttribute_t) | class | differs |

